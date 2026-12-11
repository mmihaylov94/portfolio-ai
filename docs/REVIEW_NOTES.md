# Review notes

Past regressions to check when a change touches the relevant code. See
[`CLAUDE.md`](../CLAUDE.md) for review and test requirements.

- A pydantic `ValidationError` carries the raw input. Settings errors printed the database password
  and the OpenAI key until `hide_input_in_errors=True`, and FastAPI's 422 echoes the request body
  unless the handler drops `input`.
- pydantic's lax mode coerces: JSON `true` and `1.0` pass as `1` for an `int` or a `Literal[-1, 1]`
  field, and `"1"` passes for an `int`, though a `Literal` refuses it.
- A pydantic validator has to raise `ValueError`. A `TypeError` escapes as a 500.
- pydantic-settings' `extra="forbid"` polices only the `.env` file and constructor arguments, never
  OS environment variables. In production, where compose passes `.env` in as environment
  variables, a misspelt key is silently ignored.
- FastAPI validates an endpoint's own parameters after its dependencies have run, so a dependency
  with side effects can run and then be followed by a 422. It reads and parses the body before any
  dependency, though, the key check included.
- An exception with no handler becomes Starlette's plain-text 500, not JSON, unless a handler for
  `Exception` is registered.
- Removing a setting breaks every existing `.env` that still has it: `extra="forbid"` rejects the
  key, and nothing that reads the settings starts. The change has to tell the owner to delete it.
- Code in an `except` block can raise too, a log call included. A step that has to happen on every
  way out, such as ending a queue or freeing a slot, goes first or in `finally`, never after the log
  line.
- Starlette's `BaseHTTPMiddleware` runs the app in a task group of its own and wraps `receive`, so a
  client leaving can cancel an endpoint that would otherwise finish. Middleware here stays pure
  ASGI.
- uvicorn builds its own event loop and ignores the policy `portfolio_ai/__init__.py` sets. On
  Windows that is a Proactor loop, which psycopg's async mode can't use, so anything else that
  creates its own loop needs the selector loop too.
- Postgres `text` can't hold a NUL character. Input containing one fails only at the insert, after
  everything before it has run and been paid for, so it has to be rejected at validation.
- The unit tests quietly read the developer's `.env`, passed locally and failed in CI.
- `asyncio.create_task` needs a strong reference kept to the task, or the task can be
  garbage-collected mid-flight. `CancelledError` must propagate, never be swallowed.
- A Typer app with a single command treats that command's name as an unexpected argument unless
  the app has an `@app.callback()`.
- `docker compose restart` doesn't re-read `.env`; `docker compose up -d` does.
- `\b` counts an apostrophe as a boundary, so `I'm Mihail\b` matches inside "I'm Mihail's
  assistant". A pattern that must not match a possessive needs `(?!')` after it.
- A hash over `model_dump()` depends on the code as well as the data: a new optional field adds
  `"field": null` to every dump and changes every hash. Hash with `exclude_defaults=True`.
- YAML keeps the last of two equal keys without a word, and `extra="forbid"` never sees the
  first. A hand-edited YAML file needs a loader that refuses repeated keys.
- On Windows, `shutil.which` searches the current directory first unless
  `NoDefaultCurrentDirectoryInExePath` is set, which it isn't by default. It doesn't stop a
  planted executable there the way it does on Linux.
- A dataset's `must_include` or `must_not_include` phrase is a hard rule, and a correct
  paraphrase can fail it: "solution architect" for "Solutions Architect", or a retired label
  quoted as retired. Try a few faithful rewordings against each one before a dataset's first
  complete run freezes it. A `must_not_include` meant to catch a retired label names the label
  ("RPA Developer"), never a word the knowledge base still uses fairly elsewhere ("RPA").
- A before-and-after that changes two things at once (a prompt and an effort) proves only what
  an isolating check measured. Check each case a write-up calls "fixed" against the isolated
  run, not the full one.
- `word in text` is a substring test, not a word test: "mail" is in "email". Tokenise before
  matching words, and match against the part of the text that means it.
- The prepare step checks that each expected document is indexed, not that it is current. A
  dataset written against edited articles has to run after those edits are pushed and ingested,
  or the run that freezes it grades against the old text.
- `re.sub` never re-checks its own replacements, so a replacement can join the text next to it
  into a new match. A filter whose output must be clean has to run again on that output, or
  accept the gap and say so. Streamed, it also has to hold back whatever a later removal could
  join, because a piece already sent cannot be taken back.
- A migration edited after it was applied doesn't run again. The dev database keeps the old
  shape, and the edited downgrade fails on what was never added. Check `alembic current` against
  what changed.
- A syntax check is not the consuming library's check: `net.isIP` accepts addresses Express's
  `trust proxy` parser throws on. Validate a setting by compiling it with the library that uses it.
- An SSE relay that stops mid-line and then writes a blank line dispatches the partial event,
  truncated data and all. Relay whole events.
- A shutdown flag checked in middleware misses requests already past it, such as one whose body
  was still arriving. Check it again where the work starts.
- `paths-ignore` means not every commit gets an image, so "the image tagged with main's head" may
  not exist. A rollback pins the digest the container is actually running.
- `node --test` has no timeout by default, and `--test-timeout` bounds whole files as well as
  single tests. A CI job running it needs `timeout-minutes`.
- A browser's URL parser rewrites what a text filter approved: it reads `\` as `/` in an http or
  https address, so `https://mihaylov.io\projects\x` leads to `/projects/x`. Check or restrict the
  address the browser will follow, not only the text the filter saw.
- Windows PowerShell 5.1's `>` writes UTF-16LE with a byte-order mark, and it is the only
  PowerShell on the owner's machine. A script whose product is a file writes the file itself, with
  an explicit encoding, rather than printing it for a redirect.
- A `v-if` that removes the focused control (a suggestion list, a retry button, a submitted form),
  or a `disabled` set on it, drops keyboard focus to `<body>`. Move focus somewhere that stays
  before the element goes.
- Git Bash's `/tmp` is not a path Windows Python can open: MSYS translates it only in
  command-line arguments, not inside a script or a heredoc. Files that Python reads go in a
  Windows path both can see.
- A safe-to-send rule worked out on a stream's raw text misses structure that a removal
  creates: in `[a b]` + a deleted URL + `(url)`, a link spans a space the raw scan saw as free.
  Test the streamed output by cleaning it again, on generated input built to assemble such
  structure, not only on hand-written samples.
- Code that runs on every streamed piece must cost in proportion to that piece. Rescanning a
  buffer that crafted text can stop from ever being cut is quadratic, and a regex with a
  `{0,300}` bound backtracks up to that bound at every failed start.
- A privacy sentence written from a column's name says the wrong thing: `referrer` holds the page
  the chat was used on, not where the visitor came from. Describe stored data from the code that
  fills it.
- A qualifier in one `##` section of an article does not travel with another. Each is retrieved
  alone, so a caveat belongs in every section whose claim needs it.
- An index existing is not an index being used. On a hundred rows the planner usually scans;
  write "has an index" unless `explain` shows otherwise.
- Linking a repository publishes everything in it. Read its CLAUDE.md, agent prompts and README
  as a recruiter would before the link ships.
- Copy that restates an approved line more strongly ("could not", "searched through", "first")
  makes a new claim. Check the difference against the approved wording.
- A changed default breaks every documented sequence that leaned on the old one: after the eval
  default moved, `run --label x` then `compare baseline x` spanned two datasets, with a paid run
  between. Search the docs for the command, not for the old value.
- A hard phrase with a hyphen or a space is missed in the non-breaking forms a model writes
  (U+2011 in "gpt-5-mini", U+00A0 in "90 days"). NFKC does not fold U+2011 to `-`. Check that
  the matcher folds both sides.
- `expected_doc_ids` written case by case drifts: one sentence earns an article a listing for
  one question and not for the next. Tabulate the cases that rest on the same sentence, before
  the dataset's first run freezes it.
- A test that pins a default to "the newest file on disk" moves the default onto a draft the
  moment one exists. Check the docs say where a draft lives.
- An example command that carries a real run's label stops working once that run exists.
  Examples use a label that is free.
- Escape sequences typed into a tool call can arrive decoded: `\u3000` as an invisible character,
  `\\` as one backslash. Scan written files for invisible and control characters.
- A setting value an older image does not know breaks an image rollback: a `Literal[...]` field
  is a closed list per image, and the rollback runs the old image on today's `.env`. A release
  that adds a value says how `.env` goes back first.
- A fingerprint of content is not a fingerprint of ids. `ingestion --force` gives every chunk a
  new id and leaves the documents' fingerprint alone, so anything stored by chunk id needs the
  ids checked as well.
- Hiding rows of a table does not take them out of a total that was added up earlier. When a
  figure is left out as not comparable, look for every count it was folded into.
- `print(None)` beside a setting whose valid value is `none` differs by a capital and means the
  opposite. A check that prints a setting prints "not set" in words.
- Postgres can return `id = any(array)` rows in the array's order by itself, so an "in the order
  asked" test passes with the reordering deleted. Ask for one id twice: no query returns a row
  twice.
- `copy == first`, both read through the function under test, cannot see a column that function
  drops. Compare what was read with what was written.
- A check made by `prepare` and again per case is two checks: a refusal that can only happen
  after the run is created uses the label and leaves a failed run behind a dry run that passed.
- A boolean has every reader it has: `fallback_used` is the analytics signal and also what
  takes the sources off a reply. Grep each reader before widening what sets it.
- A re-grade holds another run's answers. Counting "answers" across runs counts those twice:
  count each once, or say "readings".
- Folding white space removes the line breaks a "not across sentences" character class leans
  on, and a full stop inside a word (Node.js) is not the end of a sentence.
- A limit tested from one side is not pinned. Test the value at the limit and the one past it.
- A claim about how often ("more often than not", "both models") is a count. Make the count
  before writing the sentence.
- An article or an eval case that names the model pins the evals to it. The first change of
  model makes the article false, and correcting the article makes the case false. Neither
  names a model, a reasoning-effort setting, the judge or the dataset's size.
- A field's definition in the docs and the rule applied in the data can part company. Read the
  definition before changing how a field is filled, and change the two together.
- "What the evals exist to change" is the list of options `evals run` takes. Check an article
  and a reference against `--top-k` and `--max-search-rounds` as well as the models.
- A serialisation is not the text: `model_dump_json()` writes a line break as a backslash and
  an "n", and a `(?<!\w)` lookbehind then sees a letter. Search the values.
- Editing an article moves the knowledge base's fingerprint, and every stored run then refuses
  `rejudge`. An example that re-grades a named run dies with the next article edit.
- A comment that says what a lookaround is for is a claim. Delete the lookaround and see which
  test fails.
- A case's note is hashed with it; a comment and the description are not. Read the notes as
  carefully as the references before a dataset's first run, and review it before that run.
- One clause can hold two facts ("built in Python with FastAPI, the OpenAI API"). Tabulate
  `expected_doc_ids` by clause, not by article.
- "Indexed" can be made "current": the dry run's fingerprint is a hash over each document's
  id and text, so it can be computed from the pushed commit and compared.
- A count and the average it explains need one denominator: style was counted over 52
  knowledge-base answers beside a mean over 56 graded ones.
- "In every run" is a count over runs. Check the ones another judge graded, and the `--only`
  runs that never asked the case.
- `\w` includes the underscore, so a `(?<!\w)` lookbehind hides a word in Markdown
  `_emphasis_`.
- An article states what its frontmatter states: the title reaches the model with every
  passage, and a check of the body alone misses it.
- An image is a file as well as a picture. Read its metadata chunks, and treat text in its
  pixels as copy that goes stale.
- Staged deletions, an unstaged edit and untracked files make three different commits. Read
  both columns of `git status` before committing a change that renames files.
- "Each" and "one" in a summary of rationales are counts too: read every rationale the
  sentence covers before writing it.
- A command that prints what visitors typed is safe at a terminal and a leak in the crontab,
  where output is the container's log. Check where each new command's output goes, and that
  the form meant to leave the database is tested for holding no question, answer or comment.
- A count taken from numbers printed to two decimals is a guess: 0.348 prints as 0.35 and is
  under 0.35. Count with a query.
- "About fifty times faster" is a measurement somebody has to have made. The first draft of
  `signals.cosine` said it of `math.sumprod`; timed, it was four.
- In a `like` pattern an underscore matches any character. A prefix that must match only
  itself is `starts_with`, and an empty prefix matches every row.
- `itertools.groupby` groups neighbours only. Look for the sort before it, on the same key.
- A count of what "can still be traced" is "any of" or "all of". Hide one article's ids with a
  CTE that shadows the table and see whether the caveat's number moves. Better: check that
  nothing is counted by an id that ingestion replaces. `doc_id` is stable; a chunk id is not.
- A test named for a property has to fail without it. Break the property in memory with a
  pytest plugin (`-p`) and run the test. `sorted(fake.embedded)` cannot count requests.
- A command run at WARNING drops the INFO line that recorded its OpenAI spend. Print the cost
  or keep the line.
- "One call" through a helper that batches is a claim about input size. Read the batch size
  before writing "one".
- A guard that sits behind a file read gives the wrong refusal where the file is missing.
  Check the image's contents, not the repository's.
- A claim about what a code page lacks is checked by encoding the character: cp1251 has the
  curly apostrophe and does not have U+2011.
- When a function gains a field, grep the docs for every table that lists what it records.
- "Add the keys only after the deploy" is true of a `.env` file pydantic reads and false of a
  container, where they are environment variables and an unknown one is ignored. Check which
  the sentence is about.
- A function in `src/` named `test_*` is collected as a test by any test module that imports
  it.
- `starttls()` with no context encrypts and verifies nothing. Read the context's `verify_mode`
  and `check_hostname`; do not take "TLS" in a comment for either.
- An error raised from an SMTP refusal must not repeat the server's words: they quote the
  addresses, and the message is logged.
- A value that goes into a mail header is checked for a line break before it gets there.
- A doc that reproduces a file (the crontab in ARCHITECTURE.md §11) goes stale with the file.
  Grep the docs for the line itself, not for the feature's name.
- A lesson that uses a feature not yet built as its example is a claim about code to come.
  Grep `docs/lessons` for the feature when it is built.
- `value not in str(error)` cannot fail for a value with a line break in it: the error prints
  its repr. Search for each line of the value.
- An `except` for a library's errors misses what it raises before it talks to anyone: smtplib
  encodes a login as ASCII and raises `UnicodeEncodeError`.
- An early "not configured" return hides a wrong argument behind it. Parse the arguments first.
- A command printed in an email is run later than the email was built, and a rolling `--since`
  has moved by then.
- A Gmail app password is not scoped to sending. Say which account it belongs to before it
  goes into a server's `.env`.
- "Happens after the event loop has finished" is a property to pin: a stand-in that refuses to
  be called while a loop is running does it.
- A command that gains a database call makes its unit tests reach for a database. Nothing
  fails at once; the suite waits for a timeout. Compare the unit suite's duration with the last
  run, and look for the stand-in.
- A `real` column gives back 0.3499999940 for 0.35. A comparison with a threshold, in SQL or in
  Python, puts a score of exactly the threshold on the wrong side unless one of them is rounded.
- Embeddings of short questions group by phrasing and by a repeated name before they group by
  subject. Ask what is being embedded before believing a cluster.
- A text derived from visitors' words that is kept after them (a gap's label) needs its own
  rule and somewhere a person sees it. Check both.
- A model's output written to a `text` column or printed in a terminal is input. Give it the
  character rule visitors' text has: a NUL stops the insert, and an escape sequence clears the
  screen.
- A "prints no question" test over a stand-in says nothing about the real function's log
  lines. Record those with `tests/log_recorder.py`, and assert first that the expected lines
  were recorded at all. structlog's `capture_logs()` misses a logger cached before a later
  `configure_logging`, and a test of what is absent passes on an empty list.
- A threshold constant needs a case on each side through the function that decides.
  `similarity > CONSTANT` asserted on fixture data passes at any value.
- A pass that sets leftovers aside one at a time never compares the leftovers with each other.
- "Told apart by X" is a count on both sides: count how many of the other kind show X too.
- A dry run that returns a literal for a figure it did not work out prints a promise.
- Check a claim about a builtin against the project's floor version: `sum()` of floats is
  compensated from 3.12.
- A claim about what the linter flags is checked by linting it. Ruff does not flag a lambda
  sort key that reads a loop variable, whatever a note about the trap says.
- "Seven words" is a count. `len(label.split())`.
- Nothing that calls a model in a loop over stored rows is bounded by the daily spending limit.
  Look for its own limit, and for a quadratic step beside it.
- A helper tested by calling the helper says nothing about the command meant to call it.
  Delete the call and run the test; drive the command with `CliRunner(charset=...)` and read
  `stdout_bytes`.
- UTF-8 written by Python is not UTF-8 in the file: Windows PowerShell 5.1 decodes a program's
  output with the console's code page before `>` or `|`, and writes UTF-16. Reconfiguring
  stdout does not help. Say which shells a redirect is right in.
- PyYAML reads U+0085 as a line break and folds it. A round-trip claim is fuzzed over
  everything the validator lets in, not a dozen chosen strings.
- `TextIOWrapper.reconfigure(encoding=...)` puts `errors` back to `strict` unless it is given
  too.
- A test with no stand-in "so that nothing is read" hangs when the property breaks. Put in a
  stand-in that raises, and give a mutation run a time limit.
- pydantic quotes the failing field's value, not every value: `X not in str(error)` for
  another field's value cannot fail.
- `model_copy(update=...)` validates nothing; `dataclasses.replace` runs `__init__`.
- "Months later" is two commit dates subtracted.
- `drop column` takes every index and constraint the column is part of, multi-column ones
  too.
- A rule that keeps visitors' words out of one place (the email) is checked against every
  later feature that takes them somewhere else, and against the sentence visitors are shown:
  the chat's notice and the assistant's article say 90 days.
- A sentence written from a reviewer's finding is checked against the finding's own output:
  "six letters of Cyrillic and box drawing" was three Cyrillic letters.
- A unit test that sends mail without `tests/smtp_fake.py` reached the real mail server once.
  `tests/unit/conftest.py` now replaces `smtplib.SMTP` for every test. Anything new that
  reaches outward needs a guard of that kind and not a habit.
- A pattern ported from JavaScript changes meaning in four places: `\s` is a different list,
  a string's length is UTF-16 units there and characters here, `\b` and `/i` are ASCII-only
  there without the `u` flag (`re.ASCII` here), and `$` also matches before a final line
  break here (`fullmatch`).
- An escape typed into a source file can arrive as the character it names. Scan a new file
  for characters outside printable ASCII: a zero-width space inside a pattern cannot be seen
  in review.
- Two timeouts in two repositories are added up: the caller's against everything the callee
  may wait for, which for an OpenAI call is the client's timeout times its attempts. Look
  for a comment or a test on each side that names the other.
- Waits at shutdown add. Each `drain(grace)` awaited in turn is another grace, and Docker's
  `stop_grace_period` is one number.
- An address that passes a loose check can be two recipients in a header: `a,b@example.com`.
  What a visitor typed meets a strict test before it goes into `To`.
- A count quoted from a trial is counted again from the trial's output, and a duration nobody
  measured is not written as a figure: "two replies in seven" was two in five, and "5 to 8
  seconds" was a guess.
- `EmailMessage` decodes `=?charset?q?...?=` in any header it is given. Text a visitor typed
  becomes a comma, a line break or a link after every check on the typed text has passed.
  Check the header the library holds, and the recipients `getaddresses` reads from it.
- A mail stand-in that keeps the `EmailMessage` object has not seen what a server sees.
  Flatten it as `smtplib` does and read the envelope and the bytes (`server.delivered`).
- `EmailMessage` refuses a header by `str.splitlines()`, which splits on U+0085; JavaScript's
  `\s` does not have it. A net stricter than the cleaning above it turns one character into a
  lost message.
- "Everything before X may fail" is an `except Exception` around each optional step, not a
  list of the errors somebody thought of. Feed the step a 200 that is not a response.
- A fixture case named for a number has to produce it: `five-is-spam` scored 6. List the
  scores a fixture holds beside its thresholds.
- The development machine's Python and the image's differ by patch level, and a
  standard-library fix can sit between them (3.12.3 against 3.12.5 for mail headers). A test
  asserts what this code guarantees, not what the interpreter happens to do.
- A flag given to some of a module's patterns is checked on all of them: `re.ASCII` was on
  the keywords and not on the link pattern.
- A heredoc is not a safe place for a script with a backslash in it. One put a backspace
  byte in a comment where the two characters of an escape were meant. Scan what a script
  wrote for control bytes.

When a finding is a new kind of mistake, suggest a one-line entry for this list.

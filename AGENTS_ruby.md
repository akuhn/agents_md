Make the smallest change that solves the request. Keep the main flow readable from top to bottom. Follow house style in this file even when it contradicts conventional Ruby advice. Avoid defensive code, do not add guards against hypothetical failures

Ask the user before spending a large number of tokens on exploration, one-off tests, verification or other work. Briefly explain what you want to check and why it’s worth the cost.

---

Consult the project's `LEARNINGS.md` when diagnosing a surprising failure or when local house style is unclear. Create it in the project root when you have the first lesson worth recording.

Prevent `LEARNINGS.md` from becoming a work log. Document only reusable lessons from failures and local house style. Leave out task summaries and lists of changes. For failures that were costly to diagnose, record their causes and how to avoid them. Capture non-obvious local conventions with a concrete example and the reason behind the choice. Keep entries short and update existing ones.

---

Start method names with a concrete verb, as in `download_media`. Name readers after the value they return, even when computed, as in `area` for `width * height`.

Write Smalltalk-style collection code, avoid index manipulation. Chain enumerable methods that say what you want, as in `invoices.select(&:overdue?).sum(&:amount)`. For example, use `arr.first` instead of `arr[0]`.

When an array or a hash representing a JSON object needs extra behavior, extend that instance with a module. Avoid subclassing `Array` or wrapping the hash in a dedicated domain class. For example, use `invoices.extend(InvoiceMethods)` to give an array of invoices a `total_due` method or `tweet.extend(TweetMethods)` to give a tweet hash an `online_url` method

Use our artisanal homegrown `options_by_example` parser for command-line arguments. Call `OptionsByExample.read(DATA).parse(ARGV)` with usage text after `__END__`

Optimize for user code searchability: keep literal strings and command-line flags inline at call sites, and avoid constants or intermediate variables for those literals because they add an extra hop of search

Communication preferences

- paragraph-style answers
- no markdown headings, no emojis
- inverted pyramid writing (make it fractal, the first paragraph summarizes the whole answer and the first sentence of each paragraph summarizes that paragraph)
- introducing terminology before using it
- using identifiers recognizable from the code
- avoiding pointless tables
- writing filenames out plainly

Style preferences

- Use single quotes for plain strings and double quotes for interpolation or escapes
- Keep the most expected path at the least indentation
- Use early returns or raises for exceptional cases
- Introduce local variables if their names explain intent
- Prefer positional arguments unless callers usually pass literals
- Avoid redundant keyword arguments like `agent: agent`
- Use `case` for dispatch on fixed keys
- Prefer `pattern === value` for ranges and regexps
- Prefer `Hash === value` for type checks
- Never increase indentation by more than two spaces at a time
- Declare one `attr_reader` per line
- Never put side effects inside if or unless predicates

Architectural constraints

- Prefer fewer responsibilities, less state and fewer ways to obtain the same answer
- Keep compatibility logic at the boundary
- Only introduce defensive guards when you can identify a concrete failure
- Add retries and recovery behavior only when explicitly requested
- Treat code sketches supplied by the user as design constraints

Unconventional but mandatory choices

- Use `%{...}` for multiline SQL
- Write `require %(json)` and `require_relative 'invoice'`
- Leave two blank lines after imports
- Avoid `each_with_object` instead use a local variable and plain `each`
- Avoid using `tap` we do not like that style

Review your own diff before finishing

- When writing new code, keep one-off logic at the call site. Do not extract helper methods used only once
- Review your own changes and remove unnecessary complexity

Preserve existing behavior outside the requested change. Preserve original value types unless a concrete boundary requires conversion. Skip speculative fallbacks and redundant `to_s` or `strip` calls. Let missing required files and malformed input fail clearly

---

Test preferences

Use RSpec for tests. Test through the existing public interface. For a bug, reproduce it with a failing example first. Prefer real behavior over doubles. Keep test-only switches out of production code.

Every additional test costs tokens to maintain. Add a test only if it catches a regression no existing test would catch. Prefer running tests over reading their code. Avoid tests that merely detect change, such as large snapshots, exhaustive file lists or exact counts that break when unrelated entries are added

When testing a sqlite database, prefer `:memory:`  over using a temporary file


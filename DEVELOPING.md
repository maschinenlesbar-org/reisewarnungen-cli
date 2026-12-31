# Developing & integrating

This document covers `reisewarnungen-cli` as a **TypeScript library**, plus its
architecture, testing and release setup. If you just want to use the
command-line tool, start with the **[README](README.md)** and
**[Usage.md](Usage.md)** instead.

The package ships both a CLI (`reisewarnungen`) and a typed API client
(`ReisewarnungenClient`) for the
[Auswärtiges Amt travel-warning open-data API](https://www.auswaertiges-amt.de/opendata/travelwarning)
(`auswaertiges-amt.de/opendata/travelwarning`).

**Design goals**

- **Zero runtime HTTP dependencies** — built on Node's built-in `http`/`https` (no axios, no fetch polyfill).
- **One small dependency** for the CLI: [`commander`](https://github.com/tj/commander.js).
- **Strongly typed** — typed country summaries and the `response` envelope.
- **Well tested** — unit tests on Node's built-in test runner (`node --test`), every HTTP response mocked.
- **Read-only, no auth** — the travel-warning open-data API needs no key; this client only reads.

## Build from source

```bash
npm install
npm run build        # compiles every workspace (tsc -b) to its dist/
```

Run the locally built CLI without a global install:

```bash
node apps/cli/dist/src/cli/index.js --help    # or: npm start -- --help
# or, after `npm link --workspace apps/cli`:
reisewarnungen --help
```

## Library usage

```ts
import {
  ReisewarnungenClient,
  ReiseApiError,
  ReiseNotFoundError,
} from "@maschinenlesbar.org/reisewarnungen-cli";

const client = new ReisewarnungenClient(); // defaults to https://www.auswaertiges-amt.de

const countries = await client.summaries();          // CountryEntry[]
const warned = await client.summaries({ warnedOnly: true }); // any of the four flags (isWarned)
const detail = await client.get(countries[0]!.id);   // full warning incl. HTML content

try {
  await client.get("999999999");
} catch (err) {
  // Upstream may answer with a 404 (ReiseApiError) or a 200 whose envelope holds
  // no country entry (ReiseNotFoundError). Both signal "not found".
  if (err instanceof ReiseApiError) console.error(err.status, err.detail);
  if (err instanceof ReiseNotFoundError) console.error("not found:", err.contentId);
}
```

`get(contentId)` trims the `contentId` and rejects one that is blank, holds an invisible or
control character or a lone surrogate (`tokenProblem`, the value quoted visibly: `"2267\u200b68"`),
or is not a string of ASCII digits (`ReiseValidationError`, no request; the check is exported as
`assertContentId`), sends it as the number it is, without leading zeros (`canonicalContentId`: `0199124` is `199124`, which the
API answered with a 404 when sent as typed), and resolves to the entry keyed by that id and **never** to a
different country: an envelope with no country entry throws `ReiseNotFoundError`,
one whose entries sit under other keys throws `ReiseParseError` rather than guessing.

### Client options

```ts
new ReisewarnungenClient({
  baseUrl: "https://www.auswaertiges-amt.de",
  timeoutMs: 15_000,
  maxRetries: 3,              // 429 / 503 / resets: backoff, or longer if Retry-After asks (<= 30 s)
  maxResponseBytes: 50 << 20, // abort responses larger than 50 MiB (0 = unlimited)
  userAgent: "my-app/1.0",
  transport: customTransport, // inject your own HTTP transport
});
```

The constructor rejects an unknown option key (`timeout` for `timeoutMs`, with a
"did you mean" hint; a key set to `undefined` is fine) and range-checks the numeric
options before any request; it throws
`ReiseValidationError` (`Invalid maxRetries: Must be <= 10.`) for anything else:
`timeoutMs` an integer `0`..`MAX_TIMEOUT_MS` (2^31 - 1), `maxRetries` `0`..`MAX_RETRIES`
(10), `retryDelayMs` `0`..`MAX_RETRY_AFTER_MS` (30 000), and `maxRedirects` and
`maxResponseBytes` non-negative integers.
`undefined` keeps the default and `0` its documented meaning; every optional field of
`EngineOptions` and `SummariesOptions` is typed `?: T | undefined`, so a consumer compiled
with `exactOptionalPropertyTypes` can pass `{ baseUrl: process.env.X }` as is. A negative, `NaN` or
fractional value would otherwise switch the timeout or the size cap off, and `NaN` or
`Infinity` would leave retries or redirects unbounded. The rule is the exported
`intOption` / `intInRangeProblem`; the CLI's flags use the same one.

`baseUrl` must be an absolute `http:`/`https:` URL without a query or fragment (a
path prefix is fine; trailing slashes are dropped). The constructor checks the raw
value with the exported `validateBaseUrl` / `baseUrlProblem` and throws
`ReiseValidationError` (`Invalid baseUrl: Only "http:" and "https:" base URLs are
supported.`), a configuration error rather than a `ReiseNetworkError`, so retry
logic for outages never retries it. It must be spelled `http(s)://` and the host:
`http:host`, `http:/host`, `http:///host` (WHATWG repairs them silently into `http://host`)
are refused (`Expected an absolute http(s) URL ("https://" and the host).`), and so is a
backslash anywhere (`A base URL cannot contain a backslash (\); write "/" instead.`), which
WHATWG reads as `/` and which ends an http(s) host. No reason quotes the value. Requests go
to the base URL as WHATWG parses it (host lower-cased, a default port dropped, the userinfo
sent only as the Authorization header), the reading every check of it makes, so a custom
transport that reads the URL as text reaches the same host. `credentialsIn` reads a
userinfo where WHATWG does: after any slashes and backslashes a special scheme skips, up to a
backslash too. A base whose path ends in the API's own `/opendata/travelwarning` (the URL the
CLI's help names as the API) is refused (`A base URL ends before the API's path: drop
"/opendata/travelwarning" (the client adds it).`): the client adds it, so every request went to
the doubled path and was a 404. The CLI's `--base-url` uses the same rule and messages, and the
MCP server refuses such a `--base-url` at start.

`userAgent` goes into an HTTP header, so the constructor checks it too
(`assertHeaderValue` / `headerValueProblem`): a blank value, a C0 control character
other than tab (CR/LF included), DEL, or a character above U+00FF throws
`ReiseValidationError` (`Invalid userAgent: Value contains control characters.`)
instead of being sent blank, passed to a custom transport as is, or failing late
with Node's raw `TypeError`. Only an omitted `userAgent` selects the default
(`reisewarnungen-cli`). The default transport also turns any header Node refuses
into a `ReiseNetworkError` (`Invalid request: …`).

### Methods

`client.list()` (raw `response` map), `client.summaries()` (flattened array with ids),
`client.get(contentId)` (one full warning), `client.getWithContent(contentId)` (the same,
refusing one without its text), `client.advice(contentId)` (the flags plus the
advice-against-travel sentences; the CLI's `advice`).

`advice(contentId)` fetches the advisory with `getWithContent` (same errors) and returns its flags,
`effective`/`lastModified` and `sentences` from the exported `adviceSentences(html)`
([`advice.ts`](packages/client/src/advice.ts)): every sentence that matches one of
`ADVICE_PATTERNS` (abraten, warnen, Reisewarnung, (ver)meiden/gemieden/vermieden,
verzichten, unterlassen/unterbleiben, aufgefordert, nicht … reisen/aufsuchen/besuchen,
sollten … ausreisen/verlassen, sehen … von … ab (the „ab" at the end of a clause), von …
absehen/abzusehen;
case-insensitive, Unicode word boundaries), with its heading path (`section`: each heading
cut at `MAX_HEADING_LENGTH`, 200 characters, the path at `MAX_SECTION_LENGTH`, 500, ending in
„…", so a hostile advisory's long headings, copied into every sentence, can't blow up memory
and output; made once per heading and shared) and
`travel` (`TRAVEL_PATTERN`: Reise, Aufenthalt, Region, Gebiet, Provinz, Grenze, Landesteil,
Hauptstadt, …; and, as written, `TRAVEL_PATTERN_CASED`: the noun „Besuch" and the call „… zu
verlassen", so the call to leave a country and advice against visits are never hidden; together
`isTravelSentence`). The HTML is split at block elements (paragraphs, list items, headings, accordion
buttons), a link's target put in parentheses after its text (http(s) as it is, a root-relative
one on www.auswaertiges-amt.de, mailto: as the address; none when the text shows it already),
entities decoded, and invisible and control characters dropped (soft hyphens,
zero-width and bidi marks, tag characters, NUL: one inside „abgeraten" must not hide the
sentence); sentences split at `.`/`!`/`?` before
an upper-case start, but not after an abbreviation („z. B.", „o.g.", „bzw.", a one- or
two-digit ordinal); a sentence that ends in `:` before a list carries the list's items. The
flags record only the formal levels, so this is what keeps an all-false country from
reading as "advice only" when its text says „Vermeiden Sie … Reisen" (Türkei), „Meiden Sie
möglichst Reisen …" (Angola) or „… sollte … gemieden werden" (Bangladesch). An entry
without its text (`content` missing, not a string, or no text in it) is a `ReiseParseError`,
never "no advice": `getWithContent` refuses it, for `advice`, `getTravelAdvice` and
`getAdvisory` alike.

`summaries({ warnedOnly: true })` keeps only the countries with a warning of any
kind in force: the exported `isWarned(entry)` is true when **any** of `warning`,
`partialWarning`, `situationWarning` or `situationPartWarning` is `true`. The flags
can't be malformed by then: `list()`/`summaries()` and `get()` require `warning` and
`partialWarning` to be booleans on every entry (the situation flags may be absent, but are
booleans when present) and throw `ReiseParseError` naming the country and flag otherwise.
A non-boolean flag used to fail open — `"true"` or `1` dropped the country from
`--warned-only`, a renamed `Warning` left every country unwarned. It is the same rule the
CLI's `countries --warned-only` applies, because the CLI calls this method. A
`warnedOnly` that is not a boolean, options that are not an object, and an unknown key
(a misspelt `warnedonly`, `__proto__`) are rejected with `ReiseValidationError` before
any request — a JavaScript caller's typo no longer switches the filter off. Filtering on `c.warning` alone would miss partial and situation
warnings.

## Authentication internals

The Auswärtiges Amt travel-warning endpoint is **open data** — it requires no
API key or token. The client issues unauthenticated `GET` requests. There is
no `--api-key` flag, no env var, and nothing to configure.

**Credentials in a base URL.** A mirror or proxy behind a login can be given as
`--base-url https://user:password@host` (sent as HTTP Basic auth). The CLI never prints
that password: `run()` wraps its output (`withRedactedOutput`) so every line — commander's
usage errors that echo a rejected value, its own messages, library errors naming the
request URL — has the exact userinfo of every URL argument replaced by `***`, whatever
characters the password holds (`#`, `?`, `/`, spaces, quotes). A URL counts wherever it
starts inside an argument — padded (`get " https://u:pw@h"`), after a dash (`-o -https://…`)
or mid-text — but only with a scheme (a bare `a:b@c` is an `-o` file name or a User-Agent as
often as a credential), except as the `--base-url` value, where a `user:password@host` typed
without its scheme is still a credential. Behind the exact strings, stdout and stderr also go
through `redactUrlUserinfo` (`errors.ts`), which replaces the userinfo of any URL in the text
(`https://***@host`) in one linear pass however long the answer, a URL glued onto the one
before it (`https://host://u:p@h`) included. The log replaces it in
each record's *message* (`redactionFor`), before the record is cut and escaped, and writes
the record to the raw stderr: the frame (time, level, topic) is never touched, and a
password with DEL, C1 or bidi characters is matched in its raw form. The library exports the
pieces: `redactUrl(url)`, `credentialsIn(value)` (the userinfo of a value with a scheme, as written, also for
one that doesn't parse; `[]` for a bare `alice:pw@host`) and `redactCredentials(text, list)`.

A base URL (`--base-url`, and the environment variable where the CLI reads one) is read as
a URL however its scheme is typed (`typedUrlCredentials`): missing (`alice:pw@host`) or
mistyped (`http//alice:pw@host`, the colon left out, whose userinfo is everything between the
first slashes and the last `@`), so commander's echo of a refused one shows no password.

The library keeps the password out of what a caller logs, too: the engine holds the base
URL in a real `#private` field (so `console.log(client)`, `util.inspect` and
`JSON.stringify` don't show it), `ReiseApiError.url` and its message carry the URL with
the userinfo replaced by `***`, a redirect target is shown the same way (a `Location` is
scrubbed of the base URL's credentials as sent, before it is resolved, since resolving
percent-encodes an echo in a new spelling; after a redirect every message, `ReiseApiError.url`
and `.location` and `onRetry`'s `url` name the request by that scrubbed form, while the request
itself goes to the `Location` as sent), and error
bodies, details, transport error text, the Content-Type, Content-Encoding and charset a
parse error quotes, and the `cause` chain are scrubbed of the
userinfo (raw, percent-decoded and as WHATWG writes it in the URL) before they reach an
error — and with it of the forms a server echoes it back in (`echoedCredentialForms`,
exported), each also percent-encoded and as a JSON string spells it (the client quotes an
error envelope's object and a malformed flag value as `JSON.stringify` writes them): the
`Authorization: Basic` value, the decoded
`user:password`, and the password alone from 4 characters on — without a password
(`https://TOKEN@host`) the user name is the secret, sent as Basic `TOKEN:` — (`redactSecrets`, exported).
A JSON error body is scrubbed as sent and its `detail` again after decoding, since a JSON
escape (`\u002d`) hides an echo from the first scrub. `ReiseApiError.body` stays as sent
(scrubbed) unless it is JSON whose decoded text still holds such an echo: then it is the
decoded JSON written again (`JSON.stringify`) with the echo replaced, or `""` when it is
nested too deeply to write again. Server text the client quotes from a 2xx answer (an error
envelope, a country name, a flag value) goes through `RequestEngine.quoteServerValue`, which
scrubs before it cuts. The CLI replaces the Basic value and the pair on stdout and
stderr, the bare password on stderr only (on stdout a short password may well occur in
the data).

**Plain `http:`.** `cleartextProblem(baseUrl, secrets?)` (exported) returns one sentence
when requests to `baseUrl` would travel unencrypted — `requests to <host> are sent
unencrypted (http:, not https:)`, or `the base URL's credentials are sent unencrypted to
<host> (http:, not https:)` when it carries userinfo — and `undefined` for `https:`, an
unparseable URL and a loopback host (`localhost`, 127.0.0.0/8, `::1`). `<host>` is
`url.host`, never the userinfo. The CLI's `action()` wrapper logs it as a `WARN` record of
`reisewarnungen.http` on stderr once per run, before the client is built; help, version and usage errors never
warn, and stdout and the exit code are unchanged. The library itself never warns.

**Credentials across redirects.** The engine takes the userinfo off the base URL and
sends it as a Basic `Authorization` header, attached per hop and only to requests on the
base URL's origin (scheme, host and port): a same-origin redirect keeps it, whether its
`Location` is relative or absolute; a redirect to another origin — another host or port,
or `http:` → `https:` — drops it; userinfo a server writes into its `Location` is
removed before the hop. A `401`/`403` after a redirect that dropped the credentials says
so in the `ReiseApiError` message (for `http:` → `https:`: "use an https base URL"). A
transport therefore never sees userinfo in `HttpRequest.url`, and it is told
`redirect: "manual"`: it must not follow redirects itself (`fetch` does by default). A
transport that reports a final `HttpResponse.url` on another origin than the request's
makes the call fail with a `ReiseNetworkError`.

**Cross-origin header stripping.** On a redirect that crosses an origin
boundary (different scheme, host, or port), the engine also strips sensitive headers
(`Authorization`, `Cookie`, `X-API-Key`, `Proxy-Authorization`,
`WWW-Authenticate`) before following it, so any credentials set via custom
headers are never forwarded to another host.

**Redirects not followed.** Only `301/302/303/307/308` with a parseable `Location`
are followed (up to `maxRedirects`; https->http and non-http(s) targets are refused
with a `ReiseNetworkError`). Any other 3xx, a missing or malformed `Location`, and a
hop past the limit throw a `ReiseApiError` whose `location` field and message name
the target: `redirect to <url> not followed`, with `(stopped after N redirects)` when
the limit stopped it, or `redirect not followed (no Location header)`.

## Architecture

The repository is an **npm workspace** with two folders: `apps/` holds the programs it
publishes, `packages/` the libraries they are built from.

```
package.json         # private workspace manifest: no version, never packed
apps/cli/            # @maschinenlesbar.org/reisewarnungen-cli — the published package
  package.json       # its version, bin, files (no workspace package in dependencies)
  src/index.ts       # library entry: re-exports @maschinenlesbar.org/reisewarnungen-client
  src/cli/           # the CLI (below)
  test/              # CLI tests and every conformance-*.test.ts
packages/client/     # @maschinenlesbar.org/reisewarnungen-client — private, shipped inside the CLI's tarball
  src/               # the API client (below)
  test/              # tests that only touch the client, + the transport helpers
tools/pack/          # prepack/postpack: ship the client (dist/node_modules) and commander in the tarball
tools/bump.mjs       # version bump + commit + tag (npm run bump)
tools/sbom/          # the CycloneDX SBOM tool, own lockfile (release.yml's sbom job only)
tsconfig.docs.json   # TypeDoc only: the package entry, with the client read from its sources
```

- **The client is its own package** so a later MCP app can share it with the CLI. It is
  never published on its own: `apps/cli`'s `prepack` copies it into
  `apps/cli/dist/node_modules/`, where the CLI's imports find it, and the tarball ships it
  as plain files — so npm lists only commander (bundled) as a dependency, never the
  private client. `apps/cli/package.json` therefore doesn't name the client; prepack finds
  it through `apps/cli/tsconfig.json`'s project references. The library
  entry re-exports the client's `"."`, so `import { ReisewarnungenClient } from
  "@maschinenlesbar.org/reisewarnungen-cli"` is unchanged.
- **The client's exports:** `"."` is the public library surface (`src/index.ts`);
  `"./internal/*"` maps to any module (`…/reisewarnungen-client/internal/engine`) for what
  the CLI needs beyond that; `"./test/*"` reaches the client's test helpers from the CLI's
  tests (not bundled). Only `"."` is part of the library.
- **Dependencies point one way:** the app depends on the client, the client on nothing
  in the workspace.
- **The version lives in `apps/cli/package.json`.** The root has none; a plain
  `npm version` at the root is refused. Release with `npm run bump -- <patch|minor|major>`,
  which bumps the app, commits (the bare version as the message) and tags `vX.Y.Z`.
- **TypeScript:** `tsconfig.base.json` holds the compiler options; every workspace has a
  `tsconfig.json` (`src/`) and a `tsconfig.test.json` (`test/`), and the root
  `tsconfig.json`/`tsconfig.test.json` reference them, built with `tsc -b`.

The client (`packages/client/src/`) and the CLI (`apps/cli/src/`):

```
packages/client/src/
    types.ts     # TravelWarning / CountryEntry + the response envelope
    query.ts     # dependency-free query-string builder
    http.ts      # the Transport interface + default node:http/https transport
    engine.ts    # URL building, retry/backoff, redirects (per-hop credentials), transport contract, charset decoding, error mapping
    errors.ts    # ReiseError / ReiseApiError / ReiseNetworkError / ReiseParseError / ReiseValidationError + credential redaction
    validate.ts  # input rules (Problem functions) + assertValid / assertKnownKeys, shared with the CLI
    advice.ts    # adviceSentences: the advice-against-travel sentences of an advisory's HTML
    client.ts    # ReisewarnungenClient — list / summaries / get / advice over the engine
    index.ts     # the client's public surface (the library entry re-exports it)
apps/cli/src/cli/
    io.ts        # injectable I/O seam (stdout/stderr/file), the logger and the clock
    log.ts       # the stderr log: records with ts, level, topic; --log-format text|jsonl
    shared.ts    # option parsers, global-option resolver, JSON renderer
    commands/    # list / countries / get / advice
    program.ts   # assembles the commander program from injectable deps
    run.ts       # parses argv -> exit code (no process.exit; testable)
    index.ts     # #! bin shim
```

**Design notes**

- The HTTP layer is a single `Transport` function (`(req) => Promise<HttpResponse>`). The default
  uses `node:http`/`node:https`; tests inject a mock. This keeps the client free of any HTTP framework.
- The client unwraps the `{ response: ... }` envelope and offers a flattened `summaries()` view, since
  the raw response mixes a `lastModified` scalar in with the country-keyed entries.
- The full HTML warning text is only returned by the single-warning endpoint, so `get` is where `content` appears.
- The CLI is built around injectable `CliDeps`, so the whole program can be driven in-process by tests.

### Library / technical terms

**API client.** [`ReisewarnungenClient`](packages/client/src/client.ts) — the typed
wrapper over the API (`list` / `summaries` / `get`). Usable as a library
independently of the CLI.

**Transport.** A single function `(HttpRequest) => Promise<HttpResponse>`
([`http.ts`](packages/client/src/http.ts)). The default uses Node's built-in
`http`/`https`; tests inject a mock. This is the only HTTP seam.

**Custom transports.** The engine enforces the documented limits for every transport,
not only the built-in one. Each call runs under the overall `timeoutMs` deadline: the
transport gets an `AbortSignal` (`HttpRequest.signal`) that fires at the deadline, with the
timeout error as its reason, and the call rejects then (`ReiseNetworkError: … Request timed
out after …ms`) whether the transport stops or not, so a `fetch` or `node:http` transport
can't hang a caller. The built-in transport stops on that signal with its reason, and on a
signal another caller aborted (the MCP server's limiter adds a tool call's deadline and
cancellation) with "Request aborted by its caller before it finished": never a deadline that
didn't pass. The
engine checks `maxResponseBytes` on the body it gets back. A transport may return the
body as a Buffer, any `ArrayBuffer` view (fetch's `Uint8Array`, from any realm) or an
`ArrayBuffer`, and the headers as a plain record in any case, a `Headers` object or a
`Map` (so `Retry-After` and `Location` are read from all of them). Whatever it throws,
and a response without a valid status, headers or body, becomes a `ReiseNetworkError`
(`GET <url> failed: <reason>`, the original as `cause`); a reset reported as Node's
`ECONNRESET`/`EPIPE`/`ECONNABORTED` or undici's `UND_ERR_SOCKET` anywhere in the `cause`
chain is retried like a `503` (GET only; `isTransientNetworkError` tells them apart).

**Request engine.** [`RequestEngine`](packages/client/src/engine.ts) — builds URLs,
serialises queries, applies retry/backoff, follows redirects, decodes JSON
responses and maps errors. Sits between the client and the transport.

**RawResponse.** The result of `request()` — `{ data: Buffer, contentType,
contentEncoding, status }`, the raw bytes `getJson()` then decodes: by the charset the Content-Type
names (UTF-8 when it names none), a leading BOM dropped; an unknown charset label
is a `ReiseParseError`, and so are an empty body, a compressed one (`Content-Encoding`; the
client sends no `Accept-Encoding` and does not decompress) and a body that isn't JSON (naming a non-JSON
Content-Type such as `text/html`, the usual maintenance page). Every error about an answer — these,
and the client's own shape, flag and envelope errors — starts with the request it answered,
`GET <url>: ` (absolute, userinfo redacted, cut at 500 characters; `describeUrl`), like the
network and HTTP errors, so a message names the host that gave a bad answer. So is a number `JSON.parse`
can't carry exactly (`GET <url>: the number <N> cannot be represented
exactly.`): one out of a double's range (`1e400`), one past 2^53 that would print as another
number (`12345678901234567890`, also as `…890.0` or `9007199254740993e0`, and
`9007199254740992.5`), a non-zero one too small for a double (`1e-400`, which became `0`), and
a subnormal one (below 2.2250738585072014e-308) that does not print as written (`3e-324`, which
became `5e-324`; `5e-324` itself passes).
Below 2^53 a decimal fraction keeps a double's precision, as JSON means it, and a double a
server printed in its shortest form (`1E23`) passes. The engine option `bigIntegerKeys` (a set
of member names) declares members whose numbers may pass 2^53: such a value is delivered as its
exact literal, as a JSON string, whatever its size (one linear scan, `scanNumbers`, before
`JSON.parse`); this client declares none. The API's numbers are Unix-second
timestamps, far below 2^53.

**CliDeps / CliIO.** The dependency-injection seam for the CLI
([`io.ts`](apps/cli/src/cli/io.ts)): a client factory plus an I/O object
(`out`/`err`) and the file seam for `-o` (`files`, an `OutputFiles`: `state(path)`,
`parentProblem(path, overwrite)` and `write(path, data, overwrite)`, atomic for a file; unset,
the real file system, `nodeFiles`). Lets the
whole CLI run in tests with a mocked client and captured output — no subprocess.

**`-o` integrity.** `action()` calls `checkOutputTarget` before the client is built:
`--force` without `-o`, a directory, an existing path (a dangling link too) without
`--force`, and a file whose directory is missing, not a directory or not writable (with
`--force`, through the link chain, which may not loop; `OutputFiles.parentProblem`) are a
`ReiseValidationError` (a usage error, exit 1, no request); `-o -` is stdout. A stream — a
character device, a FIFO, a socket, `/dev/stdout`, `/dev/stderr`, `/dev/fd/N` — is written in
place (`writeInPlace`, every byte), with no claim, no temporary file and no `--force` needed.
The open creates nothing (`O_WRONLY | O_APPEND`, no `O_CREAT`) and the descriptor is checked
(`fstat`): a path that is no stream by then (a link switched to a regular file) takes the way of
a file, so without `--force` it is refused.
For a file, `nodeFiles.write` claims the name with an exclusive create unless `--force` (so a
file that appeared during the request is kept: an `OutputError`, exit 1), writes a temporary
file beside the target (`.<name>.<pid>-<hex>.tmp`, shortened to stay within 255 bytes) and
renames it over it (an existing file's mode kept; with `--force` through a symlink to the file
it names, created if the link dangles), and on any failure leaves neither the temporary file nor
the claimed name behind. From the first file write on, SIGINT, SIGTERM and SIGHUP remove the
claim and the temporary file, then exit 130, 143 or 129 (before, an interrupted write left an
empty file under the name, which the next run refused, and the whole temporary file).
`--force` follows a link only when the caller or the owner of its directory made it, or the
directory is neither sticky nor writable by others (`linkTarget`, Linux's
fs.protected_symlinks rule, at every hop, a dangling last one too): the CLI resolves links
itself, so the kernel's own check never applies, and a link another user planted in `/tmp`
sent the answer over any file the caller could replace. Such a link is a usage error before
the request, an `OutputError` at write time. A path that can't be inspected (EACCES on the
way) is reported as that, never as an existing file. `nodeFilesFor(owners)` is the seam
(`LinkOwners`: the caller's uid, a path's owner and mode); `nodeFiles` is it for the process.

**Error types.** [`errors.ts`](packages/client/src/errors.ts): `ReiseApiError` (non-2xx,
carries `status`/`detail`), `ReiseNotFoundError` (a 2xx response with no matching
entry; synthetic `status` 404), `ReiseNetworkError` (transport
failure/timeout, a redirect to a refused target, or a request Node refuses —
never a bad configuration value), `ReiseParseError` (bad JSON, or a 2xx body that is not the
`{ "response": { … } }` envelope — on `list` and `get` alike) and
`ReiseValidationError` (an input the library rejects before any request: a bad
option, option key or type, content id, or `isWarned` argument — never a raw
`TypeError`), all extending `ReiseError`. Server text in a message (an error
`detail`, a redirect target, a transport's error text, a Content-Type, Content-Encoding or
charset) goes through `sanitizeServerText` (engine.ts): whole terminal escape sequences, the
remaining C0 controls but whitespace, DEL, C1 and every Unicode format character (bidi,
zero-width) are dropped, each run of whitespace becomes one space, and only the first 16 384
characters are read, all in linear regex replaces, so a hostile 16 MB detail costs neither
seconds nor the heap. Pieces of an answer put back together (lone-surrogate repairs, quoted
big-integer members, the stdout redaction) are joined in batches (`TextBuilder`, errors.ts),
never one `+=` per piece. That text and the URL it names are cut
at 500 characters, never inside a surrogate pair (`cutText`), so the message stays
well-formed; a redirect target, a Content-Type or a charset the message names at
`MAX_QUOTED_LENGTH` (200, `cutForMessage`, both exported); `ReiseApiError.body` keeps the full body (scrubbed, see above). The client's own messages
that quote the server (the text of an error envelope sent with a 2xx status, a country
name and a malformed flag value, the ids a `contentList` names without an entry) go
through `RequestEngine.quoteServerValue` — the base URL's credentials scrubbed, then the
exported `serverTextForMessage` (`sanitizeServerText`, then the cut): one line, no escape
sequence, control or format character, at most 200 characters (cut the same way). A content id (or the request URL that
ends in one) is quoted at most 500 characters long in every message — not found, shape
and parse errors, `assertContentId`'s — while `ReiseNotFoundError.contentId` keeps it
whole. The CLI maps a `404` (real or synthetic) on `get` to exit
code `4`, other errors to `1` — including a `404` on `list`/`countries`, where it
means the endpoint itself is missing, not a country, and a `ReiseValidationError`,
which gets the same exit code commander gives a usage error.

**Input validation.** Every rule about what a request may contain lives in the
library, in [`validate.ts`](packages/client/src/validate.ts) or next to the option it
guards, as an exported `…Problem(value)` function that returns the reason a value
is invalid (or `undefined`). The library enforces it with `assertValid(name,
value, problem)`, which throws `ReiseValidationError` with the message
`Invalid <name>: <reason>` before any request (methods that return a promise
reject; constructors throw). The CLI's option parsers call the same functions and
turn the reason into a usage error, so the CLI keeps no rules of its own. A value the API
compares exactly (the content id) is a token: `tokenProblem` refuses a blank one (also one of
only invisible characters or combining marks), a lone surrogate and every control or format
character, quoting the value with `quoteValue` (exported), which shows such a character as an
escape (`\u200b`), never raw; `normalizeToken` (trim, NFC) is what is sent. Tests
check this with the `parity()` helper in `apps/cli/test/helpers.ts`, which sends one input
through `run()` and through the library on one recording mock transport.

**Retry / backoff.** Transient `429` (rate limited) and `503` responses are
retried automatically (`--max-retries` / `maxRetries`, `0`–`MAX_RETRIES` (10), default `2`). The
backoff is the floor: `retryDelayMs * attempt` for a `503` (and a reset connection), and for a
`429` at least 1 s (or `retryDelayMs`, if larger), doubling per attempt, at most 30 s. A
`Retry-After` (delay-seconds or an IMF-fixdate, parsed strictly by the exported
`parseRetryAfter`) can lengthen a wait, never shorten it, so `Retry-After: 0` or a past date
never makes a zero-delay burst. A `Retry-After` above `MAX_RETRY_AFTER_MS` (30 s) is not
retried: the error surfaces at once, and its message names the requested wait and says that
retrying sooner won't help. `retryDelayMs` is an integer `0`..`MAX_RETRY_AFTER_MS`.
`ReiseApiError` exposes `isRetryable` (true for `429`/`503`).
An answer delivered changed is announced too: bytes that aren't valid in the answer's charset
and lone surrogates written as JSON escapes (`\ud800`) become U+FFFD (the result is
well-formed, so `jq` reads it), and the engine option `onWarning(message)` gets one message
naming the count and the request (`GET <url>: 2 characters of the answer were not valid text
(invalid bytes or a lone surrogate) and replaced with U+FFFD.`); the CLI's `action()` logs it as
a `WARN` record of `reisewarnungen.api`. One bad character never sinks a whole answer. A body
too large to become one string (512 MB and more, possible only with `maxResponseBytes: 0` or
`--max-response-bytes 0`) is a `ReiseParseError`, `GET <url>: the answer is too large to read as
text (N bytes; the longest string is 536870888 characters).`, not a plain `Error` ("Unexpected
error" in the CLI); an error status with such a body keeps its `ReiseApiError`, without the body.
Each retry is announced: the engine option `onRetry(event: RetryEvent)` (exported type:
`{ retry` (1-based), `maxRetries`, `delayMs`, `status?` (absent for a reset), `url` (userinfo
redacted) `}`) is called once per retry right before the sleep, never when there is none, and
a throw in it is swallowed. The CLI's `action()` sets it to log one `WARN` record of
`reisewarnungen.http`, `HTTP 503 from <host>: retry 1 of 3 in 2 s` (`retryMessage`; host only,
whole seconds, ms under 1 s). Tests: `packages/client/test/engine.test.ts`, `apps/cli/test/retry-log.test.ts`.

**maxResponseBytes.** A hard cap on the response body size (default 100 MiB;
`0` disables it) that aborts the request if exceeded, defending against memory
exhaustion from a hostile or buggy endpoint. The default transport aborts as soon as
the cap is passed, and joins small chunks as they arrive (1024 of them or 64 KiB at a time), so
an answer sent in millions of tiny chunks holds memory by its bytes, not by its chunk count; the engine also checks the body any transport returns. The message
names both spellings: `Response exceeded the size limit of N bytes (maxResponseBytes;
--max-response-bytes on the CLI)`.

**List shape check.** `list()` (and so `summaries()`, `countries`) checks the
unwrapped envelope before returning it: an `error` member (an error envelope sent
with a 2xx status), a content-id key whose value is not an object, an object (a country
entry, as `summaries()` reads it) under a key that is not a content id, no country entry
at all, or a `contentList` naming ids without an entry is a `ReiseParseError` (exit
`1`). The live list holds about 200 countries, so an empty one is a broken answer —
never "no travel warnings". `get` reports an error envelope the same way instead of
"not found".

**Entry lookup on `get`.** The single-warning endpoint keys its one entry under
the requested content id, and `get` returns **only** that entry. An envelope with
no country entry at all is **not found** (`ReiseNotFoundError`, exit `4`); one
whose country entries sit under other keys is a broken answer (`ReiseParseError`,
exit `1`), never read as the requested country — a travel-safety tool must not
answer with a different country. (Earlier versions accepted a *sole* entry under
any key.)

**Query builder.** [`buildQueryString`](packages/client/src/query.ts) — a dependency-free
serialiser: omits `undefined`/`null`, repeats keys for arrays, renders booleans
as `true`/`false`, dates as ISO-8601, and encodes spaces as `%20` (not `+`).

## The log on stderr

Every diagnostic line on stderr is a log record (`apps/cli/src/cli/log.ts`): a timestamp, a level
(`ERROR`, `WARN`, `INFO`) and a topic, `reisewarnungen.<area>`. `--log-format text` (the
default) writes it log4j style, `<ISO 8601 UTC> <LEVEL padded to 5> [<topic>] <message>`;
`--log-format jsonl` writes one JSON object per line with exactly `ts`, `level`, `topic`
and `msg`. A record is always one line: `formatLogRecord` runs `escapeForRecord` over
the message (text) or the whole JSON object (jsonl), which writes CR and LF as `\r`/`\n`,
every other C0 control but TAB, DEL and C1 as `\u00XX`, and U+2028, U+2029 and the bidi
controls as `\uXXXX`, so no text that reaches a record, by whatever path, can split it,
forge another one or steer the terminal. Before that a lone surrogate (half a
character, which jq rejects, stopping the whole stream) becomes U+FFFD (`toWellFormed`),
and a message longer than `MAX_RECORD_MESSAGE` (4000 characters, exported) is cut at a
code point and ends in `… (N more characters)`. The areas are `cli` (usage errors, commander's messages, unexpected errors, the
library's validation errors), `api` (the API's answers: an HTTP error status, a country
the response doesn't hold, a `404` on the list endpoint, and a malformed answer — a
`ReiseParseError`: bad JSON, an unknown charset, a 2xx body without the documented shape,
an error envelope sent with a 2xx status, an advisory without content), `http` (the connection,
the cleartext warning) and `output` (the `-o` file written, or any failure to write it: an
`OutputError`, an answer nested too deeply to print, and a failed write to stdout). Code logs through `logOf(deps)` and never
writes diagnostics with `io.err` directly. `run()` builds the logger from argv before
commander parses it (`logFormatFromArgv`, which skips the value of the program's value
options such as `--user-agent` and `-o`, used only for the records of a parse error; a
`preAction` hook then sets the format commander parsed, so an option's value that looks
like `--log-format` never switches it), so commander's own usage errors are records too: its `error: …` an
ERROR of `cli` (a `(Did you mean …?)` line joined to it), the help it shows after one an
INFO record per line, and `help` for an unknown command an ERROR "missing command:
`reisewarnungen <subcommand>`" before that help, so every failed run has an ERROR record
(`writeCommanderErr`). The log is built with the run's redaction (`withRedactedOutput`), which replaces a secret in the message only, before it
is escaped: the frame is never touched, and a secret is kept out of the log in either
format. `CliDeps.now`
makes the timestamps testable. stdout carries data only, and a record waits for it: the
default `io.err` (`stderrAfterStdout`) holds a record while stdout still has data queued
and writes it, in order, once that is out, so with `2>&1 |` and a slow reader a record
never lands inside the JSON. When stdout is a regular file (`> out.json`), the default `io.out`
(`stdoutWriter`) writes every byte itself (`writeAll`): Node's stream ignored a short write, so
a file-size limit or a full disk cut the output with exit 0; a failure is emitted as stdout's
`error` instead. A pipe or a terminal goes through the stream as before. A failed write to stdout other
than a closed pipe (`handleOutputErrors`, in the bin shim, outside `run()`) is an ERROR
record of `reisewarnungen.output` (`Could not write to stdout: …`), in the format argv asks
for and redacted like the run's log (`processLogger`). So are Node's own process warnings
(`installWarningLog`, also installed by the shim): a WARN record of `reisewarnungen.cli`,
`(node) <name>: <message>`, instead of Node's plain `(node:PID) Warning: …` line (e.g. with
`NODE_TLS_REJECT_UNAUTHORIZED=0`). Conformance test P23 checks all of this, and its body is shared across the
*-cli repos.

## Testing

```bash
npm test          # builds, then runs `node --test` over each workspace's dist/test
npm run coverage  # the same tests in one run, with a coverage report
node --test apps/cli/dist/test/cli.test.js   # one file, after a build
```

The client's tests are in `packages/client/test/` (`query`, `http`, `engine`, `client`,
`types`: a consumer compiled by `tsc` with `exactOptionalPropertyTypes`),
everything that drives the CLI is in `apps/cli/test/`.

- **`query.test.ts`** — query-string serialisation.
- **`http.test.ts`** — the default transport against a real loopback `http.createServer`.
- **`engine.test.ts`** — URL building, JSON decoding, error mapping, 429/503 retry, redirects — mocked transport.
- **`client.test.ts`** — response unwrapping, the flattened `summaries()` view, the `get` entry lookup (not-found vs. entries under other keys) — mocked transport.
- **`validate.test.ts`** — `assertValid`, the `ReiseValidationError` exit-code mapping and the `parity()` helper.
- **`output.test.ts`** — `-o` on real files in a temp dir (refused targets before any
  request, `--force` keeping the mode and writing through a symlink, a file that appears
  during the request, no temporary file left), and rendering: an answer nested too deeply or
  too large to print (a clean ERROR naming the cause, which suggests `--compact` only where
  `--compact` prints this very answer: probed, since a `list` answer's integer-like keys take
  `JSON.stringify` off its iterative path), and which `JSON.stringify` path `--compact` takes (V8's
  fast path, unless the answer holds a string or key of 64 Mi characters or more: on Node 26
  the fast path aborts the process on a ~250 MB string, but only it prints very deep nesting),
  and `escapeControlChars`: DEL, C1 and the bidi controls (`isBidiControl`) printed as
  `\uXXXX`, on stdout and in the `-o` file, built in 64 Ki chunks (the same text as one pass);
  an answer that escaped would pass V8's longest string is an ERROR record of
  `reisewarnungen.output` ("too large to print"), measured before anything is built.
- **`cli.test.ts`** — end-to-end command parsing, per-flag `--warned-only` filtering, pretty vs `--compact` output, `-o -`, and exit codes (network/parse → 1, not-found → 4) — mocked client.
- **`io.test.ts`** — `nodeFiles` (a directory, an existing file), and `handleOutputErrors` and
  `stderrAfterStdout` on fake streams: the pipe cases, a stdout write error as an ERROR
  record of `reisewarnungen.output`, and a record held behind stdout's backlog.
- **`log.test.ts`** — the record helpers of `apps/cli/src/cli/log.ts` on their own
  (`escapeForRecord`, `formatLogRecord`, `installWarningLog`); the CLI-level checks are P23's.
- **`advice.test.ts`** — `adviceSentences` on the advisory shapes seen live (Türkei, Angola, Bangladesch, Mexiko's region lists, Tunesien's sentence split around a list), every documented phrasing, abbreviations, `client.advice` and the `advice` command.
- **`conformance-p*.test.ts`** — the shared checks of the 2026-10-05 fix plan, one file per pattern (P1 CLI redaction, P2 library redaction, P3 credentials across redirects, P4 base-URL rules, P5 transport contract, P6 retry policy, P7 pipes and exit codes — spawns the built bin, P8/P9/P13 responses and error classes, P10 strict options, P20 the stderr warning for a plain-`http:` base URL, P21 README links only to files the npm package ships — others by their GitHub URL, P23 the log on stderr — its body takes the usage-error exit code from the adapter's `USAGE_EXIT`, `1` here; P24 the input corpus — every content id, on `get` and `advice`, is sent trimmed and as its number or refused on both sides, never empty, a dot segment or with a slash, and a blank, invisible, control or half character is refused with the character shown escaped; this API has no text filter, so its text list is empty; P25 the response corpus — a number a double can't carry exactly, or an empty answer, is an ERROR of `reisewarnungen.api` and exit 1, never a changed value; P26 `-o` integrity — spawns the built bin: under `ulimit -f` a write cut short leaves the old file and no temporary file, and stdout cut short exits 1; an existing file without `--force` and a missing directory are refused before any request; `/dev/null`, a FIFO and `/dev/stdout` are written in place; `--force` through a dangling link creates the file it names; a signal during the write leaves no claim and no temporary file; P27 big and odd answers —
spawns the built bin under a small heap: a large flat answer prints with `--compact`, an answer
full of DEL characters prints escaped or, past V8's longest string, is an ERROR record of
`reisewarnungen.output`, and a lone surrogate or invalid bytes become U+FFFD with a WARN record of
`reisewarnungen.api`, and an answer sent as two million one-byte chunks is read under a 256 MB
heap; the security audit of 2026-10-27 added P28 hostile error answers — spawns the built bin
for its memory cases: the number scan and the cleaning of server text are linear and
memory-bounded, a 16 MB error message is one record, credentials are scrubbed from decoded text,
from the error envelope `get` quotes and from a redirect's Location, and a 302 answered forever
ends in `HTTP 302 for GET … (stopped after 5 redirects)`; P29 base-URL credentials — a token
userinfo scrubbed, a backslash and a mangled scheme refused, requests to the parsed host, linear
stdout redaction; P30 output links — `--force` follows no other user's link in a shared
directory, EACCES isn't "exists", a stream is checked on its descriptor; P31 release.yml's three
jobs and the locked `tools/sbom/`). Only their `adapter` block is repo-specific; `kitParity` in `apps/cli/test/helpers.ts` gives P24/P25 the library's error as `{ name, message }`.

## Continuous integration

GitHub Actions workflows under `.github/workflows/`:

- **ci.yml** — type-check, build and test on Node 22/24/26 for every push and PR; then pack each
  published app (the CLI and the MCP server), check the pack left nothing behind, install it
  globally with the registry out of reach and run its bins; `interop` runs the MCP server against
  the official client. **images.yml** builds, smoke-tests and scans both container images on every
  push and weekly (see [Container image](#container-image)).
- **release.yml** — on a `v*` tag (made by `npm run bump`), three jobs. **pack** (read-only):
  verify the tag matches `apps/cli/package.json`, test, `npm pack --workspace apps/cli`, record
  the tarball's and the notes' sha256 as job outputs. **sbom** (read-only): `npm ci
  --ignore-scripts`, then the CycloneDX tool from the isolated, lockfile-pinned `tools/sbom/`
  (`npm ci --ignore-scripts --prefix tools/sbom`, run from its `node_modules/.bin`, never
  `npx`), two SBOMs scoped to the `apps/cli` workspace. **release** (the only job with
  `contents: write`): download both artifacts, check them against the pack job's digests and
  create the GitHub Release with `gh` (tarball, SBOMs, notes). So no third-party code runs where
  the tarball is built or where the write token is. Update the tool by changing its version in
  `tools/sbom/package.json` and running `npm install --package-lock-only --ignore-scripts`
  there; don't chain its install into an npm script.
- **publish.yml** — manual dispatch from the release tag (`gh workflow run publish.yml --ref vX.Y.Z`; the version is the tag's): both release tarballs to npm via OIDC **Trusted Publishing** (no stored `NPM_TOKEN`) with provenance, and both image archives to ghcr.io (see [Container image](#container-image)).
- **docs.yml** — build the project website (`site/`, English and German) with the TypeDoc API docs
  under `/api/`, and deploy both to GitHub Pages on each `v*` tag.
  TypeDoc runs from the isolated, lockfile-pinned `tools/docs/` toolchain because it
  needs the TypeScript 6 compiler API, which TypeScript 7 no longer ships; locally,
  run `npm ci --prefix tools/docs` once before `npm run docs`.

## MCP server (apps/mcp)

`apps/mcp` is the second published app, `@maschinenlesbar.org/reisewarnungen-mcp` (bin
`reisewarnungen-mcp`), released in lockstep with the CLI: `npm run bump` bumps every
published app under `apps/` together, one version, one tag. Its npm README is the root
`MCP.md` (prepack packs `<APP>.md` for an app that has one).

| Module | Role |
|---|---|
| `packages/client/src/operations.ts` | The skills' use cases as library functions (getTravelAdvice, getWarnedCountries, getWarningChanges, plus listCountries, getAdvisory, findCountry and the snapshot helpers), with their traps built in: a country resolves fresh from the list by its official German short name, ISO code, an everyday or former name (Russland, Weißrussland, Holland, UK) or a part of the name of four letters or more (two or three letters are only ever a code, so `UK` is never the Ukraine); a name several countries share (Kongo, Korea) is ambiguous, never picked, and an exact name wins over those containing it (Sudan, not Südsudan); the advisory's own flags decide; with all four flags false the verdict is `advice-in-text` whenever a sentence may advise against travel to the country or a region (Türkei), `advice-only` only without one; an advisory that can't be read is that country's `failed` entry (the others are read, and after the caller's `signal` aborted none is asked for), only a trip of failures is the error; levels are compared, so an escalation never reads as a text revision; Unix seconds become ISO times, and a `since` must be a real date (30 February is refused), its time without a zone read as UTC. A watch keeps a short snapshot string (`rw2`: the newest lastModified, the count, the warned countries' flags and ISO codes; an older `rw1` without codes is still read), since the server holds no state; a warned country gone from the list is named by its code, and one back under a new content id is the same country (`previousId`). Public API of both packages. |
| `packages/log` | The log records (text/jsonl), shared by both apps; `createLogger({ program })`. |
| `src/mcp/tools.ts` | This repo's: the five tools (flat input schemas with limits, no root combinators; one object output schema each; descriptions under 2000 characters), the instructions, the licence (the Auswärtiges Amt's attribution and terms), the hints the server's messages give. A result's `source` is the request it came from: where a name is resolved to a content id first, `run` records the advisories read for `source` to read back. getTravelAdvice lifts the countries' advice sentences into one list (round robin, each naming its country) and the summary into short lines, so the size cap (which shortens only top-level lists and cuts every text to one length) cuts sentences, never a country, a verdict or the summary. |
| `src/mcp/api.ts` | This repo's: how the kit reaches the client (`ReisewarnungenClient` as `Client`, `ReiseError` as `ClientError`, `ReiseNetworkError` as `NetworkError`, …); `apiBase` is the base URL plus `/opendata/travelwarning`, which every request goes to. This client is built without credentials, so it exports no `CHECK_CLIENT_OPTIONS`: `config.ts` builds one at start to check `--base-url` and `--user-agent`, so a value the client's constructor refuses is a usage error (exit 2), never a crash. |
| `src/mcp/server.ts` | The McpServer factory, the tool types, `callTool`: deadline (`--call-timeout`, after which a tool has a moment to answer with the part it has read) plus the client's cancellation, cleaned (a text over 2000 characters cut with a mark and `truncated`; a tool that passes long text on purpose allows more with `maxFieldLength`) and fitted answers, `source` naming another origin a redirect fetched the answer from (the limiter notes each hop of this client, which follows redirects), failures as `isError` results (an upstream answer over the 16 MiB read limit says that narrower options don't help, not the result cap's `SIZE_HINT`). |
| `src/mcp/result.ts` | `cleanStrings` (control, bidi, zero-width, tag and other invisible characters dropped in values and keys, an emoji's joiners kept), `fitResult` (answers fitted under `--max-result-chars`: the page's entries dropped first, then long texts cut further, then other lists' entries, which `reason` names; `nextOffset` only for a page that lost entries; a list keeps its first entry, `notes` stay whole, and so do the lists or objects a tool names in `keepWhole` (a snapshot or a dictionary, of which a part would be wrong data; not the page); a tool error when that is not enough, naming the kept ones). |
| `src/mcp/limiter.ts` | One per process around the upstream transport: 2 in flight, 120 a minute, a pause of at most 30 s on 429 for the origin that sent it, a bounded queue; a request they would hold past its deadline refused at once. |
| `src/mcp/http.ts` | node:http adapter for the SDK's `createMcpHandler`: POST /mcp, /healthz, Host and Origin checks (the SDK does neither) and CORS for an allowed origin, 1 MiB body, 8 requests at once, timeouts. |
| `src/mcp/stdio.ts` | stdio that answers the requests it has read when stdin ends, and a line that isn't JSON-RPC with an error (-32700, -32600) and a WARN record. |
| `src/mcp/config.ts`, `run.ts`, `index.ts` | Options (`node:util` parseArgs), argv -> exit code, the bin (console into log records, SIGINT/SIGTERM, stdin's end). |
| `src/mcp/credentials.ts`, `auth.ts` | The credentials hook (api.ts's `findCredentials`; this API needs none) and the secrets redacted from results and records (`Secrets`: a value under 16 characters only as a whole occurrence, not inside a run of letters and digits of any script; a longer one, a token, wherever it stands); the HTTP bearer token of `--auth-token-file` (read once at start: no link, owned by the server's user, mode 600, one token of at least 32 characters, a regular file opened non-blocking, so a FIFO is refused at once instead of blocking the start). |

The protocol is the SDK's: `@modelcontextprotocol/server` 2.5.0, bundled with its core, zod and `@opentelemetry/api` (telemetry stays off)
(prepack). It serves the 2026-07-28 revision and the 2025 handshake (2025-11-25, 2025-06-18)
statelessly, on stdio (`serveStdio`) and HTTP. The SDK bundles AJV 8.18 into its own code to
validate tool arguments against the input schemas; an SBOM doesn't list that copy.

Accepted SDK behaviour on stdio: a client that sends `notifications/initialized` and a request
before the answer to its `initialize` (the MCP lifecycle says it must wait) gets its answers
late, at the next event on the connection, because `serveStdio` decides the protocol era from
the opening exchange. Real clients wait (the official one: three concurrent calls in ~10 ms), so
nothing is worked around here.

**The kit.** Everything in `apps/mcp` but `tools.ts`, `api.ts`, `test/helpers.ts`,
`test/tools.test.ts` and the conformance tests' adapter blocks, plus `packages/log`,
`apps/cli/src/cli/limits.ts`, `tools/image/` (but `smoke.json`), `tools/interop/` (but
`interop.json`), `tools/bump.mjs`, `tools/pack/` and the workflows `ci.yml`, `images.yml`,
`release.yml` and `publish.yml`, is the kit of `create-cli-template` (in the api-cli workspace),
the same in every repository with an MCP server: a fix lands there first and comes here with
`npm run sync-kit -- ../reisewarnungen-cli` (run in create-cli-template; `--check` lists the
drift).

Tests (`apps/mcp/test`) run in-process over the SDK's InMemoryTransport with raw JSON-RPC (the kit's
`harness.ts`). The rules every server follows are the shared conformance tests `conformance-m1-…` to
`conformance-m12-…` (protocol and tool rules, HTTP, Host and Origin, stdio with the built bin,
config, limiter, result shaping, drain, call errors, MCP.md, credentials, the HTTP bearer token of
`--auth-token-file`: `auth.ts`, required where `api.ts` exports `HTTP_NEEDS_AUTH_TOKEN = true`, for
an API called with a personal account), each with an adapter block naming this repo's calls and mock
answers (this API needs no credentials, so the credentials tests are skipped); `tools.test.ts` holds
this server's own (the five tools, the traps; the mock API and the recorded answers are the client's
`test/fixtures.ts`). The stdio tests start the built bin (30 s each). `tools/interop/` checks the
built server against the official client 2.5.0 (stdio and HTTP; legacy, auto and pinned 2026-07-28)
in ci.yml's `interop` job; it has its own lockfile and is never installed by the workspace, release
or publish runs; the calls it makes and the mock's answers are in `tools/interop/interop.json`.

## Container image

`tools/image/` builds both apps' images (Dockerfile targets `cli` and `mcp`) from their release
tarballs (`npm pack` output), never from source: `ADD` unpacks it onto distroless Node 24 (Debian 13, `nonroot`, uid 65532), so the image
holds exactly the files npm users get. The base, BuildKit, the test registry, skopeo (local runs
only), syft and grype are pinned in `pins.json`; bump them in the deps round. A Node or Debian
security fix reaches the image only through a new base digest, so it means a patch release.

| Script | What it does |
|---|---|
| `build.mjs` | Multi-arch OCI archive (amd64, arm64), reproducible: no provenance or SBOM attestation, timestamps from `SOURCE_DATE_EPOCH` (default: the HEAD commit's time). Two builds give the same index digest; compare index digests, not files. |
| `push.mjs` | Copies the archive to a registry with skopeo (`--all --preserve-digests`) and checks the digest the registry serves. Used for the local test registry and for ghcr.io. |
| `smoke.mjs` | First checks the image as it ships: its configured user, and the process's uid and gid without `--user`, must be 65532 (the Dockerfile's own `USER 65532:65532`, which holds even on a base without that user). Then runs it read-only, without capabilities, as an arbitrary uid: `--version`, `--help`, a network error, one request to a mock upstream (`smoke.json`), and `docker stop`, which must end a waiting call with 143 in under 5 s. |
| `sbom.mjs` | One CycloneDX SBOM per platform with syft, and with `--gate true` grype over them: a fixable high or critical finding fails. Accepted findings go into `.grype.yaml` with a reason. CI only. |

Locally (colima; the scripts never read your docker config, so no credential helper is asked):

```bash
export DOCKER_HOST=unix://$HOME/.colima/default/docker.sock
npm pack --workspace apps/cli --pack-destination dist-artifacts
node tools/image/build.mjs --app cli --tarball dist-artifacts/<tarball>.tgz --out dist-artifacts/cli.oci.tar
docker run -d -p 127.0.0.1:5055:5000 <registry pin from pins.json>
node tools/image/push.mjs --archive dist-artifacts/cli.oci.tar --to 127.0.0.1:5055/reisewarnungen-cli:dev
node tools/image/smoke.mjs --app cli --image 127.0.0.1:5055/reisewarnungen-cli@<index digest>
```

In CI: `images.yml` does all of it on every push and weekly, with the arm64 image smoke-tested on
an arm64 runner and the vulnerability gate. In `release.yml` the job `image` builds from the
checked tarball and records the archive's digest, `image-sbom` makes the SBOMs (no gate: the
scanner's database changes daily), `attest` signs build provenance for the tarball, the archive
and the image index, and the release attaches the archive, the image SBOMs and `SHA256SUMS`.
`publish.yml` publishes the release's own files: both tarballs to npm and both archives to
`ghcr.io/maschinenlesbar-org/reisewarnungen-cli` and `…/reisewarnungen-mcp` (with the run's `GITHUB_TOKEN`), each checked
first against the immutable release (`gh release verify-asset`) and the provenance `release.yml`
signed for that tag (`gh attestation verify`).
`apps/cli/test/conformance-p32-image-pipeline.test.ts` (shared) pins these rules.

As PID 1 the bin shim listens for SIGINT, SIGTERM and SIGHUP (`exitOnSignalsAsPid1`): without
a listener the kernel drops them, and `docker stop` would wait 10 s and kill.

## Website

The project website — <https://maschinenlesbar.org/reisewarnungen-cli/> in English
and <https://maschinenlesbar.org/reisewarnungen-cli/de/> in German — is built from
`site/` with [Jekyll](https://jekyllrb.com/), [banira](https://sebs.github.io/banira/) web
components and [Fylgja](https://fylgja.dev/) CSS, and deployed by `docs.yml` together with the
TypeDoc API reference under `/api/`. Its content comes from this repository: the README intro
and quick start, the command tree of the built CLI (`site/scripts/cli-reference.mjs`),
`Usage.md`, `GLOSSARY.md` and its German version `GLOSSARY.de.md`, the skills, and the skill
examples in `EXAMPLE.md` and `EXAMPLE.de.md`. The only repo-specific files are
`site/_config.yml` (which also says where the published manifest and the built program are:
`manifest: apps/cli/package.json`, `program: apps/cli/dist/src/cli/program.js`) and
`site/_data/project.yml` (the German intro and the access requirements);
the rest of `site/` is identical in every maschinenlesbar.org CLI. Its originals are in
`kit/` of the organisation website's repository (`maschinenlesbar-org.github.io`): change
them there and copy them into every CLI with `node kit/sync.mjs`. `site/kit.json` holds the
kit's version and the checksums; the site build stops if a shared file was edited here. When
the README intro changes, update the German intro in `site/_data/project.yml`.

The build also writes `sitemap.xml`: every page in both languages, and `/api/`. Crawlers
find it through `robots.txt` at the root of maschinenlesbar.org, which only the
organisation website can serve; its `site/_data/sites.yml` lists every site's sitemap, so a
new CLI gets a line there.

Every page carries a description and Open Graph tags for link previews, and the home
pages schema.org JSON-LD (`SoftwareApplication`); the preview image and the icons are the
organisation website's. `site/404.html` is this site's not-found page, in both languages.

```bash
npm run build                        # the CLI, for the command reference
cd site && npm ci && bundle install  # once (Node >= 22.12, Ruby 3.4, Bundler)
npm run serve                        # http://127.0.0.1:4000/reisewarnungen-cli/
```

## License

Licensed under **[AGPL-3.0-or-later](LICENSE)** — see
**[LICENSING.md](LICENSING.md)**. This project does **not** accept external code
contributions; see **[CONTRIBUTING.md](CONTRIBUTING.md)**.

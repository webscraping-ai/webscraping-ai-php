# Changelog

All notable changes to this project will be documented in this file.

The format is based on [Keep a Changelog](https://keepachangelog.com/en/1.1.0/),
and this project adheres to [Semantic Versioning](https://semver.org/spec/v2.0.0.html).

## [Unreleased]
### Changed

- Error messages fall back to the body's `error` field before `HTTP <status>`, so `/ai/*` errors (e.g. 400 `{"error":"Invalid question"}`) keep their text.
- Docs: `text()` returns the page as Markdown (boilerplate stripped), not "visible text".
- Docs: `data()`'s `country` has no fixed `us` default. Without it, Indeed country sites (e.g. `uk.indeed.com`) use that site's country and everything else uses `us`; some dedicated parsers ignore it.
- Docs: the README now lists the page options by their real camelCase named-argument names (`jsTimeout`, `waitFor`, `customProxy`, …), so copied calls work.
- Docs: `selectedMultiple()`'s `$selectors` docblock no longer claims an empty list returns the whole page (the API never does).
- Docs: the `/data` example shows the live output (`type` `book`, `currency` `£`), and the `/data` error notes cover the retryable 500 `timeout` and `ai_unavailable` (not charged).
- Docs: the `fields()` `result` wrapper is documented in the API spec now, so it is no longer described as a divergence; every value is a string or `null`.
- Docs: example.com no longer has an `<h1>` (or, without JS, any `<a>`), so the README and `bin/smoke.php` select `title` (and `title`, `p`); the `selectedMultiple()` shape note now says the response holds one array per selector, in request order.
- `bin/smoke.php`: the `/data` any-site check also accepts a 500 `ai_unavailable`.
- Docs: `serp()` no longer states numeric `page`/`pages` limits (the old 1–100 and 1–5 are out of date); the current limits are in the API docs (https://webscraping.ai/docs#serp). The `pagination` key list mentions `pages_capped` (`true` when the API stopped a `pages` run at its page limit).
- **Breaking:** requires PHP 8.3 or newer (`composer.json` `php` was `^8.2`; 8.2 reaches end of life on 2026-12-31). CI tests on PHP 8.3 through 8.6 (8.2 dropped, 8.5 and 8.6 added), and php-cs-fixer uses the `@PHP83Migration` rule set.

## [4.3.0] — 2026-10-24
### Added

- `serp()` accepts `pages`, `location`, `uule`, `lat`, `lon` and `radius`. Every search runs from one fixed location (`location`, `lat` + `lon` or `uule`, otherwise the capital of the `gl` country), so repeats and later pages stay consistent; `gl` defaults to the location's country. `pages` (1–5) fetches consecutive pages as one de-duplicated list, billed per results page returned (see https://webscraping.ai/docs#serp). The response adds `search_parameters.pages`/`location_requested`/`location_used`/`lat`/`lon`/`radius`, `organic_results[].page` and `pagination.pages_returned` when they apply.
- `serp()` validates the new options before sending: `pages` or `radius` < 1 and a NAN/infinite `lat`/`lon` throw `\InvalidArgumentException`. Ranges and combinations are left to the server (a 400, not billed).
- `lat`/`lon` are sent as plain decimals rounded to 7 fractional digits (`1e-7` → `0.0000001`, `48.0` → `48`), independent of the `precision` ini setting; PHP's own float-to-string switches to exponent form (`1.0E-7`), which the API rejects.
- `Client::serpLocations(?string $q = null, ?int $limit = null)` for the new `/serp/locations` endpoint: look up names for `location` (free; `limit` < 1 throws `\InvalidArgumentException`). Returns the decoded list of `SerpLocation` objects.
- `bin/smoke.php` adds a `serp` call with `location: 'Austin, TX', pages: 2` (asserts `location_used` contains "Austin" and non-empty results) and a `serpLocations(q: 'austin', limit: 3)` call (asserts the first `canonical_name` contains "Austin").

### Changed

- Docs: stop stating credit prices (they're set server-side and change); link to https://webscraping.ai/docs pricing instead.

## [4.2.0] — 2026-09-25
### Added

- `Client::data()` for the new `/data` endpoint: structured JSON for a page on a supported site (e.g. YouTube, TikTok, X, LinkedIn, Instagram, Reddit), with optional `country`, `transcript` and `transcriptLanguage`. Returns the decoded `DataResult` JSON (`request_parameters`, `parse_status`, `data`). Priced per site (see https://webscraping.ai/docs#data).
- The URL is not checked against a list of sites client-side (only non-blank; a blank `url` throws `\InvalidArgumentException`), so sites added on the server work without a client upgrade. An unsupported URL or page type returns a 400 that is not charged (`BadRequestException`). Its message lists what is supported.
- `data()` accepts `array $params` for provider-specific query parameters added server-side later, sent as-is. Numeric keys are sent as strings. `api_key`, `url`, `country`, `transcript`, `transcript_language` (use the named arguments, even when unset) or a non-scalar value throws `\InvalidArgumentException`.
- `bin/smoke.php` adds a YouTube `/data` call (asserts `parse_status` `ok`, provider `youtube` and a non-empty `data.title`) and an `https://example.com/` call that must come back as a server 400 whose message contains `Unsupported URL`.

### Security

- Transport errors no longer leak the API key. HTTP clients embed the request URL (which carries `api_key`) in their error messages — Guzzle ends connect/timeout errors with `for https://...&api_key=KEY` — and that text was copied into `ApiConnectionException`/`ApiTimeoutException` on every endpoint, with the raw PSR-18 exception (whose `getRequest()->getUri()` also holds the key) chained as `previous`. Messages are now redacted (`api_key=[REDACTED]`), the original exception is no longer chained (its class name is kept in the message), and non-PSR `\RuntimeException`s thrown by an HTTP client are wrapped and redacted too.

## [4.1.0] — 2026-09-25

### Added

- `Client::serp()` for the new `/serp` endpoint: parsed search engine results for a query (`q`, optional `engine`, `gl`, `hl`, `page`). Returns the decoded `SerpResult` JSON. Priced per search (see https://webscraping.ai/docs#serp); failed searches are not charged.
- `serp()` validates its input before sending: whitespace-only `q` and `page` < 1 throw `\InvalidArgumentException` (the server also rejects an invalid page with a 400, not billed; checking client-side saves the round trip). Pages are 1–100: the server rejects a `page` above 100 with a 400.
- `bin/smoke.php` now asserts on result shape (non-empty results, SERP `organic_results` and echoed `q`, a non-empty `selected_multiple` match, `fields` `result` key), runs page tools with `js=false` + datacenter proxy to keep the sweep cheap, catches every exception per case, redacts the API key from failure output and prints single-line previews.

### Fixed

- `fields()`, `selectedMultiple()`, `serp()` and `account()` no longer fail with an `assert`/`TypeError` when a 2xx response isn't JSON; they now throw `ApiException` (status 200, raw body in `$responseBody`), keeping every failure inside the `WebScrapingAIException` hierarchy.

## [4.0.2] — 2026-07-17

### Changed

- Documentation: expanded README — API docs, signup/dashboard links, badges, and links to the other official clients.

## [4.0.1] — 2026-06-21

### Fixed

- The default HTTP client now applies a request deadline. When no PSR-18 client is injected and Guzzle is available, the client is built with `timeout` (60s) and `connect_timeout` (10s) so requests can no longer hang indefinitely on connect or body reads. Both are configurable via new constructor parameters; injecting your own client opts out.

## [4.0.0] — 2026-05-12

### Changed (breaking)

- **Complete rewrite.** The package is no longer generated from the OpenAPI spec; it is a hand-authored, idiomatic PHP client. There are no deprecation shims — pin to `^3.2` if you need the old surface.
- **Namespace moved** from `OpenAPI\Client\` to `WebScrapingAI\`.
- **Public surface simplified** to a single `WebScrapingAI\Client` with one method per endpoint. The old per-tag classes (`AIApi`, `HTMLApi`, `TextApi`, `SelectedHTMLApi`, `AccountApi`) are gone.
- **HTTP client is now PSR-18.** Guzzle is no longer a hard dependency — bring any PSR-18 / PSR-17 implementation you like. `php-http/discovery` is used to auto-resolve one if none is supplied.
- **Minimum PHP raised to 8.2.**
- **License changed** from Unlicense to MIT.

### Added

- Typed exception hierarchy for every documented status code: `BadRequestException` (400), `PaymentRequiredException` (402), `AuthenticationException` (403), `RateLimitException` (429), `ServerException` (500), `GatewayTimeoutException` (504), all inheriting from `ApiException`.
- Transport-level exceptions: `ApiTimeoutException`, `ApiConnectionException`.
- Marker interface `WebScrapingAIException` implemented by every SDK exception.
- Custom query encoder correctly handling the three encoding styles the API mixes (`deepObject` for `headers`/`fields`, `form` for `selectors`, flat for everything else).
- PHPUnit test suite, PHPStan level-8 analysis, php-cs-fixer config, GitHub Actions CI matrix on PHP 8.2 / 8.3 / 8.4.

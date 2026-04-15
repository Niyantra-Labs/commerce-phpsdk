# Niyantra Commerce PHP SDK - TODO

Parallel to [`commerce-gosdk`](https://github.com/Niyantra-Labs/commerce-gosdk),
[`commerce-rustsdk`](https://github.com/Niyantra-Labs/commerce-rustsdk), and
[`commerce-tssdk`](https://github.com/Niyantra-Labs/commerce-tssdk). The
surface area mirrors the Go SDK one-to-one; package/idiom choices are
PHP-native. Track the Go SDK's TODO when adding new endpoints so all SDKs
stay in sync.

## Phase 1: Core SDK

### 1.1 Project Setup
- [ ] Initialize composer package — vendor name `niyantra-labs`, package `commerce`, published as `niyantra-labs/commerce`
- [ ] `composer.json`: authors, `license: "MIT"`, description, homepage, keywords, support URLs
- [ ] `psr-4` autoload mapping `Niyantra\Commerce\` → `src/`
- [ ] `autoload-dev` mapping `Niyantra\Commerce\Tests\` → `tests/`
- [ ] Set up `src/` layout — `Client.php`, `ClientBuilder.php`, `Models/`, `Services/`, `Exception/`, `Support/`, `UsageReporter.php`, `WebhookVerifier.php`, `OfflineVerifier.php`
- [ ] PHP version requirement: `"php": ">=8.1"` — typed properties, enums, readonly, first-class callable syntax, `never` return type
- [ ] Runtime dependencies: `psr/http-client: ^1.0`, `psr/http-factory: ^1.0`, `psr/http-message: ^2.0`, `psr/log: ^3.0`. BYO HTTP client (Guzzle, Symfony HttpClient, Laminas, or any PSR-18 impl) — stay framework-agnostic.
- [ ] Suggested packages in `composer.json`: `guzzlehttp/guzzle`, `symfony/http-client`, `php-http/discovery` so consumers get zero-config autodiscovery
- [ ] Optional `php-http/discovery` integration that auto-resolves PSR-18 client and PSR-17 factories when nothing is injected
- [ ] Dev dependencies: `phpunit/phpunit: ^10`, `phpstan/phpstan: ^1.11`, `phpstan/phpstan-strict-rules`, `friendsofphp/php-cs-fixer`, `rector/rector`, `infection/infection` (mutation tests), `symfony/var-dumper`, `nyholm/psr7`, `php-http/mock-client`
- [ ] `phpunit.xml.dist` — bootstrap via composer, coverage whitelist on `src/`, strict mode on
- [ ] `phpstan.neon.dist` — level max, `treatPhpDocTypesAsCertain: false`, extensions for phpunit + strict rules
- [ ] `.php-cs-fixer.dist.php` — PSR-12 + Symfony + declare-strict-types enforcement
- [ ] `rector.php` — PHP 8.1 set + quality/strict sets
- [ ] `Makefile` (or composer scripts): `fmt`, `lint`, `stan`, `test`, `test-coverage`, `infection`, `rector`, `audit`
- [ ] `LICENSE` (MIT, same text as Go SDK)
- [ ] `.gitignore` (vendor/, composer.lock kept, .phpunit.cache/, .php-cs-fixer.cache, coverage/, .phpstan-cache/)
- [ ] `.editorconfig`
- [ ] `declare(strict_types=1);` enforced on every file (php-cs-fixer rule)

### 1.2 Type System & Models
- [ ] Shared: `ListParams`, `ListResponse`, `ApiError`, `DataResponse`, `Metadata`, `Address` (all immutable `final readonly class`)
- [ ] `ListParams` value object with `limit`, `offset`, `search`, `sort`, `status`, `withLimit()`, `withOffset()`, ... named constructors
- [ ] `ListResponse<T>` — generic-via-phpdoc `@template T` with `array<int, T>` data + `int $total`
- [ ] Exception hierarchy: `CommerceException` (base) → `ApiException` (status + `ApiError` payload), `HttpException`, `RateLimitedException` (with retry-after), `ValidationException`, `CryptoException`, `TimeoutException`, `CanceledException`
- [ ] `Organization` model + `CreateOrganizationParams` / `UpdateOrganizationParams` / `ListOrganizationsParams`
- [ ] `Product` model + create/update/list params
- [ ] `Plan` model + create/update/list/compare params
- [ ] `Customer` model + create/update/list params
- [ ] `Contact` model + create params
- [ ] `License` model + create/bulk-create/validate/revoke/suspend params
- [ ] `LicenseValidationResponse` + `ResolvedFeature`
- [ ] `Activation` model + activate/deactivate params
- [ ] `Machine` model + create/update/list params
- [ ] `Subscription` model + create/update/renew/pause/resume/cancel/change-plan/seats params
- [ ] `SubscriptionMutationResult` + `ProrationPreview`
- [ ] `Entitlement` model + create/update/list/override params
- [ ] `Addon` model + create/update/list params
- [ ] `LicenseAddon` + purchase params
- [ ] `UsageMeter` model + create/update/list params
- [ ] `UsageReport`, `UsageReportBatch`, `UsageSummary`
- [ ] `UsageAdjustment` + `UsageCredit` models
- [ ] `Order` model + `LineItem` + create/update/list params
- [ ] `Payment` model + refund/reconcile params
- [ ] `Invoice` model + list params
- [ ] `WebhookEndpoint` + `WebhookEvent` models + create/update/list params
- [ ] `WebhookEventEnvelope` + `WebhookEventType` backed enum (`enum WebhookEventType: string`) mirroring gosdk constants
- [ ] `Application` + `ApiKey` models + create/list/revoke params
- [ ] `OfflineCertificate` model + create/verify/list/revoke params
- [ ] `ReferralProgram`, `ReferralCode`, `ReferralEvent` models + params
- [ ] `CommissionPlan`, `Affiliate`, `AffiliateLink`, `AffiliateEvent` models + params
- [ ] `CommissionPayout` model + create/list params
- [ ] `AuditLog` model + list params
- [ ] `SigningKeyResponse`, `HealthResponse`
- [ ] `readonly` class properties everywhere; mutators return new instances
- [ ] Optional fields typed as `?T` and omitted from JSON via a `JsonSerializer` helper that strips nulls at serialisation time (matching Go's `omitempty`)
- [ ] Money fields typed as `int` (minor units, matching Go's `int64`); dates as ISO-8601 `string` with a `DateTimeImmutable` parse helper exposed for consumers
- [ ] `JsonSerializable` implemented on every request-side model; response-side hydrators are explicit `fromArray(array $data): self` static constructors
- [ ] Shared trait `HydratesFromArray` for the reflection-based hydrator used by models that don't need custom logic

### 1.3 HTTP Client
- [ ] `Client` class holding base URL, auth, org id, retry policy, rate limiter, PSR-18 client, PSR-17 factories, PSR-3 logger
- [ ] `ClientBuilder` (fluent) with `apiKey()`, `baseUrl()`, `bearerToken()`, `orgId()`, `httpClient()`, `requestFactory()`, `streamFactory()`, `uriFactory()`, `userAgent()`, `timeout()`, `rateLimit()`, `retryPolicy()`, `logger()`, `build()`
- [ ] Service namespaces exposed as methods (`$client->customers()`, `$client->licenses()`) returning lightweight service objects sharing the `Client`
- [ ] API key auth — `X-API-Key` header
- [ ] JWT bearer auth — `Authorization: Bearer <token>` (takes precedence over API key when both set)
- [ ] Org scoping — `X-Org-ID` header, swappable via `$client->setOrgId($id)`
- [ ] Per-call override via an options array on every service method (`['orgId' => ..., 'idempotencyKey' => ..., 'timeout' => ...]`)
- [ ] Client-side rate limiting via a hand-rolled token-bucket backed by `microtime(true)` math (no external deps)
- [ ] Automatic retry with exponential backoff for 429 + 5xx — configurable `maxRetries`, `initialBackoffMs`, `backoffMultiplier`, `maxBackoffMs`, jitter
- [ ] Respect `Retry-After` header (seconds or HTTP-date)
- [ ] JSON request body via `json_encode` with `JSON_THROW_ON_ERROR` and null stripping
- [ ] JSON response decoding with `json_decode(..., flags: JSON_THROW_ON_ERROR)` falling back to `HttpException` on malformed bodies
- [ ] Error response parsing — decode `{"error": {"code", "message", "details"}}` into `ApiException` carrying `code`, `message`, `status`, `requestId`
- [ ] Query param helpers (`buildQuery(ListParams $base, array $extras)`) returning a canonical query string
- [ ] Thread-safety note: PHP is share-nothing per-request, so org id writes are plain property assignments — no locking
- [ ] Default `User-Agent` derived from `composer.json` version read at construction time
- [ ] Debug hooks via PSR-3 logger — request/response metadata at `debug` level, retries at `info`, errors at `warning`
- [ ] `executeUnprefixed()` path for `/health` (same carveout as other SDKs)

### 1.4 Service Implementations
Each service is a `final class` that holds a reference to the `Client`. All list methods return `ListResponse`. Single-item fetches return the model; 404 → `ApiException`.

- [ ] `OrganizationService`: list, create, get, update, delete
- [ ] `ProductService`: list, create, get, update, delete
- [ ] `PlanService`: list, create, get, update, delete, compare
- [ ] `CustomerService`: list, create, get, update, delete
- [ ] `ContactService`: listContacts, addContact, deleteContact
- [ ] `LicenseService`: list, create, bulkCreate, get, revoke, suspend, reactivate, reissue, features, validate, listAddons, purchaseAddon, getUsage, upsertEntitlementOverride
- [ ] `ActivationService`: activate, deactivateByKey, list, get, deactivate
- [ ] `MachineService`: list, create, get, update, delete, decommission
- [ ] `SubscriptionService`: list, create, get, update, renew, pause, resume, cancel, changePlan, updateSeats
- [ ] `EntitlementService`: list, create, get, update, delete
- [ ] `AddonService`: list, create, get, update, delete
- [ ] `UsageMeterService`: list, create, get, update, delete
- [ ] `UsageService`: createAdjustment, grantCredits
- [ ] `OrderService`: list, create, get, update, pay
- [ ] `PaymentService`: list, refund, reconcile
- [ ] `InvoiceService`: list, get, send
- [ ] `WebhookEndpointService`: list, create, get, update, delete
- [ ] `WebhookEventService`: list, get, retry
- [ ] `ApplicationService`: list, create, get, update, delete
- [ ] `ApiKeyService`: list, create, get, rotate, revoke, delete
- [ ] `OfflineCertificateService`: issue, verify, list, get, approve, revoke, reissue
- [ ] `ReferralProgramService`: list, create, get, update, delete
- [ ] `ReferralCodeService`: list, create, get, disable
- [ ] `ReferralEventService`: list, create, get, qualify, reward, reject
- [ ] `CommissionPlanService`: list, create, get, update, delete
- [ ] `AffiliateService`: list, create, get, update, delete, approve, reject, suspend, terminate
- [ ] `AffiliateLinkService`: list, create, get, update, disable
- [ ] `AffiliateEventService`: list, create, get, review
- [ ] `CommissionPayoutService`: list, create, get, approve, pay, fail, reverse
- [ ] `AuditLogService`: list
- [ ] `SystemService`: signingKey, health (bypasses `/api/v1` prefix)

### 1.5 Specialized Features
- [ ] `UsageReporter`: HMAC-SHA256 signed usage report ingestion via ext-hash (`hash_hmac('sha256', $payload, $secret, true)`); signing payload format `{apiKey}|{timestamp}|POST|/api/v1/usage/reports|{body}` byte-identical to the Go/Rust/TS SDKs
- [ ] `WebhookVerifier`: HMAC-SHA256 signature verification with constant-time compare via `hash_equals`
- [ ] Framework-agnostic input — accept PSR-7 `ServerRequestInterface` *or* a plain `['headers' => ..., 'body' => ...]` array so the same verifier works in Laravel, Symfony, Slim, Laminas, or raw PHP
- [ ] Middleware adapters (documented, not shipped by default): Laravel middleware, Symfony event subscriber, Slim middleware
- [ ] `OfflineVerifier`: Ed25519 certificate verification via `sodium_crypto_sign_verify_detached` (ext-sodium, bundled with PHP ≥ 7.2); no network required
- [ ] Certificate format `base64(payload).base64(signature)` matching other SDKs, splitting on the last `.`
- [ ] Iterator-based pagination — `listAll()` returns a `Generator<T>` that fetches pages on demand via `yield`
- [ ] `collectAll(Generator $iter, int $cap = PHP_INT_MAX): array` helper with an optional cap

### 1.6 Documentation
- [ ] `README.md` with badge row, install snippet (`composer require niyantra-labs/commerce`), quick-start, full endpoint table
- [ ] `doc/developer-guide.md` with architecture notes, retry semantics, auth flows, PSR-18 BYO-client setup examples for Guzzle + Symfony HttpClient
- [ ] PHPDoc with `@param`, `@return`, `@throws`, `@template` on every public method
- [ ] Generated API docs via `phpdocumentor/phpdocumentor` under `dist/docs/` (opt-in via `composer run docs`)
- [ ] `examples/quickstart.php` — license management
- [ ] `examples/usage_reporting.php` — HMAC-signed batches
- [ ] `examples/webhook_handler_psr7.php` — framework-free PSR-7 handler
- [ ] `examples/webhook_handler_laravel.php` — Laravel route + middleware
- [ ] `examples/webhook_handler_symfony.php` — Symfony controller
- [ ] `examples/offline_verification.php` — Ed25519
- [ ] `examples/pagination.php` — generator consumption
- [ ] `examples/subscription_lifecycle.php`

---

## Phase 2: Testing

### 2.1 Unit Tests (PHPUnit)
- [ ] Client construction and builder tests
- [ ] Request building tests — assert final URI, headers, body using `php-http/mock-client` or a hand-rolled PSR-18 double
- [ ] Error decoding tests (malformed JSON, missing fields, non-JSON bodies, HTML error pages)
- [ ] Retry logic tests — mock PSR-18 returning 429, 500, then 200; assert attempt count and backoff timing via an injectable clock
- [ ] Rate limiter tests — inject a fake clock to verify spacing, burst allowance, fairness
- [ ] Query parameter building tests (null pruning, array serialisation, nested values)
- [ ] Exception hierarchy tests (`instanceof` narrowing, `$e->getCode()`, `$e->getRequestId()`)

### 2.2 Service Tests (with php-http/mock-client)
- [ ] Organization CRUD
- [ ] Product CRUD
- [ ] Plan CRUD + Compare
- [ ] Customer CRUD + Contact
- [ ] License CRUD + Validate + BulkCreate
- [ ] Activation Activate/Deactivate
- [ ] Machine CRUD + Decommission
- [ ] Subscription lifecycle (create, renew, pause, resume, cancel, change-plan, seats)
- [ ] Entitlement CRUD + Override
- [ ] Addon CRUD + Purchase
- [ ] UsageMeter CRUD
- [ ] Usage Adjustment + Credit
- [ ] Order CRUD + Pay
- [ ] Payment List + Refund + Reconcile
- [ ] Invoice List + Get + Send
- [ ] Webhook Endpoint CRUD
- [ ] Webhook Event List + Get + Retry
- [ ] Application + ApiKey CRUD
- [ ] OfflineCertificate lifecycle
- [ ] Referral Program/Code/Event
- [ ] Affiliate/Link/Event/Payout
- [ ] AuditLog List
- [ ] System SigningKey + Health

### 2.3 Specialized Feature Tests
- [ ] `UsageReporter` HMAC signature generation tests with golden vectors shared across all SDKs
- [ ] `UsageReporter` retry behaviour tests
- [ ] `WebhookVerifier` signature verification tests (known-good + known-bad vectors)
- [ ] `WebhookVerifier` timestamp tolerance tests (within / outside skew window)
- [ ] `WebhookVerifier` edge cases (missing headers, expired, tampered body, length-mismatched signatures, case-insensitive header lookup)
- [ ] `OfflineVerifier` Ed25519 verification tests with keypair fixtures generated via `sodium_crypto_sign_keypair`
- [ ] `OfflineVerifier` expiry + grace-period tests
- [ ] `OfflineVerifier` machine fingerprint matching tests
- [ ] Generator pagination tests (empty, single page, multi-page, error propagation on later page)
- [ ] `collectAll` cap tests

### 2.4 Integration Tests
- [ ] Fixture helpers — build a `Client` with a pre-seeded mock PSR-18 + in-memory response queue
- [ ] End-to-end license lifecycle (create → validate → activate → deactivate)
- [ ] End-to-end subscription lifecycle
- [ ] End-to-end usage reporting (signing → ingestion)
- [ ] End-to-end webhook delivery

### 2.5 Framework Compatibility Tests
- [ ] Laravel 10 + 11 smoke test via a minimal application skeleton (service provider binding, facade access, middleware)
- [ ] Symfony 6 + 7 smoke test (bundle registration, DI wiring, event subscriber)
- [ ] Slim 4 smoke test
- [ ] WordPress plugin smoke test (the SDK should load cleanly inside a plugin bootstrap — no namespace collisions)

### 2.6 Mutation Tests
- [ ] Run `infection` on the crypto + retry + error-decoding paths with a minimum MSI (Mutation Score Indicator) of 80

---

## Phase 3: Enhancements

### 3.1 Observability
- [ ] PSR-3 logger integration for request/response debug lines
- [ ] Request timing metrics emitted on the logger (`durationMs`, `attempt`, `retries`)
- [ ] Retry attempt events
- [ ] OpenTelemetry integration via a thin adapter in a separate `niyantra-labs/commerce-otel` package so the core stays PSR-only

### 3.2 Advanced Client Features
- [ ] Middleware chain — `$client->use(fn($request, $next) => $next($request))` for request/response interception, layered on top of the PSR-18 client
- [ ] Custom header injection per-request via the method options array
- [ ] Proxy support documented via Guzzle's `proxy` option and Symfony HttpClient's `proxy` option (not a hard dep)
- [ ] Configurable retry / backoff / jitter
- [ ] Idempotency-Key auto-generation for POST (UUID v4 via `ramsey/uuid` suggested, falls back to a hand-rolled `random_bytes`-backed generator)
- [ ] Request ID propagation (`X-Request-ID` in + out, exposed on exceptions as `$e->getRequestId()`)

### 3.3 Developer Experience
- [ ] PHPDoc examples for all major types and methods
- [ ] Typed webhook event dispatch — `$router->on(WebhookEventType::LicenseIssued, fn($event) => ...)` with narrowed event-data types via PHPStan generics
- [ ] Builder pattern for complex params (hand-written, chainable, readonly-friendly via `with*` methods)
- [ ] Batch operation helpers (parallel license creation via `GuzzleHttp\Pool` or `Symfony\Component\HttpClient::stream` — documented examples, not a hard dep)
- [ ] CLI tool (`bin/commerce`) for SDK exploration — lives in a separate `niyantra-labs/commerce-cli` package so the core stays dependency-light
- [ ] `CONTRIBUTING.md` with setup, coding standards, and PR guidelines
- [ ] PHPStan generic-type testing via the `phpstan/phpstan-phpunit` extension to lock in the public API shape

### 3.4 Additional Helpers
- [ ] Machine fingerprint generation utility (hashes stable machine inputs; documents per-platform differences)
- [ ] License key format validator
- [ ] Offline certificate caching helper with pluggable storage (PSR-16 `CacheInterface`)
- [ ] Webhook event router (type-safe dispatch table backed by the `WebhookEventType` enum)
- [ ] Subscription proration calculator (client-side preview mirroring server math)

---

## Phase 4: CI/CD & Release

### 4.1 CI Pipeline
- [ ] GitHub Actions workflow: install, phpstan, php-cs-fixer --dry-run, phpunit on PHP 8.1 / 8.2 / 8.3 / 8.4
- [ ] Matrix across Linux, macOS, Windows
- [ ] Lowest + highest composer dependency resolution (`--prefer-lowest` + default)
- [ ] Test coverage reporting via `xdebug` + codecov
- [ ] `roave/security-advisories` in `require-dev` to block known-vulnerable transitive deps
- [ ] `composer audit` on every PR
- [ ] Infection mutation test job with MSI gate

### 4.2 Release Management
- [ ] Semantic versioning with git tags — `v0.x.y` during pre-1.0, `v1.0.0` once the API stabilises
- [ ] `CHANGELOG.md` (keepachangelog format), updated per PR
- [ ] Packagist auto-sync webhook on tag push
- [ ] `packagist.org` listing verification after each release
- [ ] `composer validate --strict` gate in CI

### 4.3 Quality Gates
- [ ] Minimum 80% line coverage, 75% branch coverage
- [ ] PHPStan level max clean on `src/`
- [ ] Zero php-cs-fixer diffs on `--dry-run`
- [ ] `declare(strict_types=1);` enforced on every file
- [ ] Infection MSI ≥ 80 on crypto + retry + error paths
- [ ] Semver compatibility check between releases via `roave/backward-compatibility-check`
- [ ] Security audit of crypto operations (review HMAC, Ed25519, `hash_equals` usage)

---

## Phase 5: Advanced Features

### 5.1 Code Generation
- [ ] OpenAPI spec-driven code generation pipeline (via `openapi-generator` PHP templates or a custom pipeline)
- [ ] Auto-generate models from the Commerce server's OpenAPI schema
- [ ] Sync SDK types with server schema changes on a scheduled CI job
- [ ] Generated mock implementations for consumer testing

### 5.2 Performance
- [ ] Benchmark harness via `phpbench/phpbench` for client construction, request building, and signature generation
- [ ] Concurrent request throughput benchmarks (Guzzle pool + Symfony HttpClient::stream)
- [ ] Memory profiling for large batch operations
- [ ] Response streaming for large lists via PSR-7 streams
- [ ] Preload file hints for OPcache-heavy deployments

### 5.3 Ecosystem
- [ ] Laravel package (`niyantra-labs/commerce-laravel`) with service provider, facade, middleware, artisan commands
- [ ] Symfony bundle (`niyantra-labs/commerce-symfony-bundle`) with DI wiring and event subscribers
- [ ] Slim 4 middleware package
- [ ] WordPress plugin scaffolding
- [ ] gRPC client support (when Commerce adds gRPC — likely via `spiral/roadrunner-grpc` or `grpc/grpc`)
- [ ] GraphQL client support (when Commerce adds GraphQL)
- [ ] SSE / event streaming client for real-time updates
- [ ] Multi-region client with failover
- [ ] Admin SDK variant (higher-level abstractions layered over the core client)

---

## PHP-specific notes

**Parity policy**: every checkbox in the Go SDK's `TODO.md` must have an
equivalent here. When adding new domains to the Commerce server, update
all four SDK TODOs simultaneously so they don't drift.

**Idiom translations (Go → PHP)**:
- Go's `*T` optional request fields → PHP `?T` typed properties; a
  `JsonSerializer` helper strips nulls at serialisation time (equivalent
  to `omitempty`).
- Go's pointer helpers (`String(s)`, `Int(i)`) → unnecessary in PHP; use
  values or `null` directly.
- Go's `context.Context` → cancellation is rarely idiomatic in PHP-FPM
  workloads, but long-running CLI workers can pass a timeout through the
  per-call options array; the SDK translates that into the PSR-18
  client's request timeout.
- Go's `ListResponse[T]` generic → PHP `ListResponse` class with a
  `@template T` PHPDoc annotation; PHPStan enforces the generic type
  even though PHP's runtime is untyped.
- Go's iterator struct → PHP `Generator<T>` consumed via `foreach`.
- Go's `errors.Is` / `errors.As` → PHP `instanceof ApiException` plus a
  narrowed `$e->getCode()` / `$e->getErrorCode()` string check.
- Go's `time.Time` → ISO-8601 `string` on the wire (parity with gosdk)
  with an optional `DateTimeImmutable` parse helper.
- Go's `json.RawMessage` metadata → PHP `array<string, mixed>`.
- Go's `sync.Mutex` for org-id swap → plain property assignment (PHP-FPM
  is share-nothing per-request; long-running Swoole/RoadRunner workers
  get a note in the docs about request-scoped client instantiation).
- Go's `httptest` → `php-http/mock-client` for integration and custom
  PSR-18 doubles for unit tests.

**Error design**: a hierarchy of exceptions extending `CommerceException`
so callers can `instanceof`-check the broad family or narrow to a specific
subclass. Every exception carries `code`, `status`, `requestId`, and a
`previous` chain (standard PHP `$previous` parameter on `\Throwable`).

**HTTP abstraction**: the SDK depends only on PSR-18 (HTTP client), PSR-17
(HTTP factories), PSR-7 (HTTP messages), and PSR-3 (logger). Consumers
inject their preferred implementation (Guzzle, Symfony HttpClient, Buzz,
Sabre, …) or rely on `php-http/discovery` for zero-config autowiring.

**Runtime targets**: PHP 8.1+ minimum for readonly + enums + first-class
callable syntax. Tested against 8.1 / 8.2 / 8.3 / 8.4 on Linux / macOS /
Windows. Compatible with PHP-FPM, CLI workers, Swoole, and RoadRunner —
the core client is stateless except for the org-id swap, which is safe
inside a share-nothing request scope.

**Package format**: single composer package `niyantra-labs/commerce`
autoloaded via PSR-4. Framework glue (Laravel, Symfony, Slim) lives in
separate companion packages so the core stays framework-agnostic.

**Minimum requirement**: PHP 8.1 for enums and readonly properties.
Review the floor every six months in line with the official PHP support
schedule.

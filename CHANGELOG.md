# Changelog

## Unreleased

### Security

- Raised the minimum Symfony versions so that projects installing the toolkit can no longer
  resolve components affected by the Symfony security advisories of 2026-11-04 and 2026-11-25
  (among them CVE-2026-135801: `/index.phpadmin` was routed as `/admin`, bypassing path rules
  enforced in front of PHP by nginx, Apache or a WAF):
  `symfony/http-foundation`, `symfony/validator`, `symfony/config`, `symfony/filesystem` now
  require `^8.1.11`; `symfony/http-kernel`, `symfony/framework-bundle`, `symfony/security-core`,
  `symfony/security-http`, `symfony/serializer`, `symfony/doctrine-bridge` now require
  `^8.1.12`. `symfony/routing`, pulled in transitively, is declared in `conflict` below
  `8.1.12`. Symfony 8.0 is end of
  maintenance and received no fix: these packages can no longer be installed in 8.0, a
  project still on Symfony 8.0 must move to 8.1. No code change; a project still on an older patch release must run
  `composer update "symfony/*"` to install the toolkit release.

### Changed

- `PathKernelExceptionListener` now logs the exception the way Symfony's `ErrorListener` would
  have (it never runs, since the listener sets the response and stops the propagation):
  `$logger->log($level, 'Uncaught PHP Exception …', ['exception' => $throwable])`. The throwable
  is now in the log context, so structured handlers (JSON, ELK) get its class, file, line and
  stack trace instead of a plain string.
- Log levels changed: a 5xx response is still logged as `critical`; every 4xx is now logged as
  `warning` (401 and 404 were `info`, so dropped by handlers starting at `notice`; the other 4xx
  were `error`, and would trip a `fingers_crossed` handler with `action_level: error`). The
  level choice lives in the new protected `logException()` method, which a subclass can override.

## 5.1.1

### Fixed

- `ServerService::getBasePath` now includes the port when it differs from the scheme's
  default (80 for `http`, 443 for `https`), e.g. `http://localhost:8080/` instead of
  `http://localhost/`. Links built from a non-default port (common in local dev) now work.

## 5.1.0

### Security fix

- `ExceptionFormatService::getStatusCode` now returns `401 Unauthorized` for
  `Symfony\Component\Security\Core\Exception\AuthenticationException` (and its subclasses, e.g.
  `BadCredentialsException`, `UserNotFoundException`, `CustomUserMessageAuthenticationException`).
  Previously these exceptions did not implement `HttpExceptionInterface` and therefore fell back to a
  generic `500 Internal Server Error`, hiding real authentication failures behind server errors.
- `ExceptionFormatService::getArray` no longer includes the `previous` key in the JSON response when the
  formatted exception is an `AuthenticationException`, regardless of the environment. Symfony's
  `AuthenticatorManager` intentionally wraps a `UserNotFoundException` inside a `BadCredentialsException`
  to avoid revealing whether an account exists; re-exposing `previous.message` in non-prod environments
  defeated that protection and allowed account enumeration (e.g. `User "x@y.com" not found.`).

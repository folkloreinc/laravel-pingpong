# 0001. PHP 8.3+ and Laravel 12+

Status: accepted (2026-11-06)

## Decision

`laravel-pingpong` supports PHP 8.3+ and Laravel 12+, like `folklore/laravel-eclair` and the new major versions of the Folklore packages. CI tests PHP 8.3, 8.4 and 8.5 with Laravel 12 and 13. Larastan analyses the code against PHP 8.3.

Guzzle 7.8+ and 8 are both supported (`^7.8|^8.0`), as Laravel 13.26+ allows either. The package only uses Laravel's HTTP client, never Guzzle directly, so it follows what `illuminate/http` accepts. CI tests Guzzle 7 everywhere and Guzzle 8 with Laravel 13 (Laravel 12 only allows Guzzle 7); the end-to-end tests, which use Guzzle's real transport, run with both. Larastan runs with the newest versions only.

## Consequences

Applications on older versions keep their current broadcaster until they upgrade, or a 0.x line for them becomes a new decision.

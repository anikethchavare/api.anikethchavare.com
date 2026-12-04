# Changelog

This is the changelog file of `api.anikethchavare.com`. All notable changes to
this project will be documented in this file.

The format is based on [Keep a Changelog](https://keepachangelog.com/en/1.1.0),
and this project adheres to [Semantic Versioning](https://semver.org/spec/v2.0.0.html).

The format will be:
- Added
- Changed
- Fixed
- Removed
- Security
- Refactored
- Performance
- Documentation

## [1.4.0] - 2026-12-04

### Added
- Introduced the following utility namespaces under the `/v1` prefix: `ghost-protocol`.
- Created tests for the endpoints under these utility namespaces: `ghost-protocol`.
- **ghost-protocol:** Added 1 endpoint (`/generate-token`).

### Changed
- **Dependency Changes:** Added `ably` and `pymongo`. Removed `psycopg-pool` and `psycopg[binary]`. Updated `numpy`, `redis`, `pytest`, `httpx`, `orjson`, `edge-tts`, `fastapi`, `pydantic`, and `pydantic-settings`.
- Enhanced code for better performance and stability.
- Migrated request logging from PostgreSQL to MongoDB Atlas with an automated 30-day TTL log retention.
- Updated type annotations, method signatures, and docstrings across helper modules.
- Hardened `/v1/language/speech` with pre-flight stream verification and explicit attachment headers.
- Updated docstrings of helper functions and classes in the `app` package.

### Fixed
- Fixed an issue where calculating large factorials resulted in an `inf` (Infinity) response in `/v1/math/arithmetic/factorial` by serializing the result as a string.

### Removed
- Removed the cron job that was responsible for clearing request logs every 30 days.

### Documentation
- Updated `CREDITS.md` to reflect the new dependency versions.
- Updated `README.md` with better formatting, clarity, and latest dependency versions.
- Added documentation for the endpoints under these utility namespaces: `ghost-protocol`.
- Deleted instances where `Vercel Cron Jobs` was mentioned as the functionality no longer exists.
- Updated documentation to reflect the integration of MongoDB Atlas (Vercel) for request logging.
- Updated documentation to reflect the changes made to existing endpoints.
- Fixed documentation with minor formatting cleanups.

## [1.3.2] - 2026-09-05

### Changed
- **Dependency Changes:** Updated `numpy`, `redis`, `orjson`, `FastAPI`, `pydantic`, `psycopg[binary]`, and `pydantic-settings`.
- Enhanced code for better performance and stability.

### Documentation
- Updated `README.md` to reflect the new dependency versions.
- Updated `CREDITS.md` to reflect the new dependency versions.

## [1.3.1] - 2026-07-20

### Changed
- **Dependency Changes:** Updated `numpy` and `FastAPI`.
- Updated the universal error handling code according to latest coding standards.
- Removed the obsolete `X-XSS-Protection` security header.
- Enhanced indentation of code in the `server.py` file.
- Updated the GitHub repository's social preview image.

### Removed
- Removed the favicon.

### Security
- Added the `HTTPSRedirectMiddleware` middleware to securely upgrade requests to HTTPS.

## [1.3.0] - 2026-06-28

### Added
- Introduced the following utility namespaces under the `/v1` prefix: `/math` and `/entertainment`.
- **math:** Added the following sub-utility namespaces: `/trigonometry`, `/statistics`, `/algebra`, `/arithmetic`, `/complex`, and `/geometry`.
- **math:** Added 8 endpoints (`/degrees-to-radians`, `/radians-to-degrees`, `/sin`, `/cos`, `/tan`, `/cosec`, `/sec`, `/cot`) under the `/trigonometry` sub-utility namespace.
- **math:** Added 3 endpoints (`/mean`, `/median`, `/mode`) under the `/statistics` sub-utility namespace.
- **math:** Added 2 endpoints (`/discriminant`, `/roots`) under the `/algebra` sub-utility namespace.
- **math:** Added 7 endpoints (`/factorial`, `/is-prime`, `/is-even`, `/is-odd`, `/hcf`, `/lcm`, `fibonacci`) under the `/arithmetic` sub-utility namespace.
- **math:** Added 4 endpoints (`/modulus`, `/conjugate`, `/multiplicative-inverse`, `/polar`) under the `/complex` sub-utility namespace.
- **math:** Added 7 endpoints (`/circumference`, `/area-of-sector`, `/arc-length`, `/distance`, `/area`, `/volume`, `/surface-area`) under the `/geometry` sub-utility namespace.
- **entertainment:** Added 6 endpoints (`/jokes`, `/fact`, `/bored`, `/guess-gender`, `/guess-age`, `/guess-nation`).
- **math:** Created tests for the following sub-utility namespace endpoints: `/trigonometry`, `/statistics`, `/algebra`, `/arithmetic`, `/complex`, and `/geometry`.
- **entertainment:** Created tests for the endpoints under this utility namespace.

### Changed
- **math:** Specifically mentioned the unit in the `message` block of the response.
- Updated and added new dependencies.
- Standardized test function names.

### Fixed
- Changed the method of `/clear-request-logs` to `GET`.
- Fixed some test code to reflect better coding practices.
- Resolved endpoint signature type mismatches across routers.
- **math:** Removed the `ZeroDivisionError` exceptions in `/trigonometry/tan` and `/trigonometry/sec`.
- **language:** Passed the explicit `meta` block within the `/v1/language/speech` endpoint to document the rate limit of 10 requests per minute.

### Refactored
- Replaced manual URL string formatting with native `httpx` parameter dictionary mappings across all endpoints.

### Documentation
- Enhanced documentation across all endpoints to include response schema.
- Created a `FUNDING.yml` file to accept sponsorships.
- Updated the `CREDITS.md` file to include new packages and APIs.
- Updated the `README.md` file to include a section asking people to sponsor the project.
- Updated documentation to reflect the endpoint signature type mismatches across routers.
- Updated documentation to reflect the true response data types.
- Enhanced clarity among possible local exceptions clients might encounter across most endpoints.
- **math:** Added documentation for all endpoints of the following sub-utility namespaces: `/trigonometry`, `/statistics`, `/algebra`, `/arithmetic`, `/complex`, and `/geometry`.
- **entertainment:** Added documentation for all endpoints.

## [1.2.2] - 2026-06-23

### Added
- Created tests for all routes and endpoints.

### Changed
- Added new dependencies and removed redundant ones.
- Enhanced styling of docstrings.
- Changed test code of rate limiting implementation.

### Refactored
- Minimized code for fetching the favicon in the `/favicon.ico` endpoint.
- Changed implementation of loading environment variables through `pydantic-settings` instead of `python-dotenv`.
- Added a SlowAPI Redis teardown hook to fix idle connection leaks on Vercel container shutdown.

### Performance
- Changed the implementation of rate limiting to Redis via Upstash (Vercel).

### Documentation
- Added a documentation versioning note at the top of `1_introduction.md`.
- Updated documentation to highlight the new rate limiting setup via Upstash (Vercel).
- Included testing architecture and automated maintenance information.
- Enhanced consistency across all endpoint documentations.
- Improved indentation across fenced code blocks.

## [1.2.1] - 2026-06-22

### Security
- Fixed implementation of clearing request logs by validating the cron token.

### Performance
- Increased the speed of execution of the `/speech` endpoint in the `language` utility namespace.

### Documentation
- Enhanced consistency across the documentation.

## [1.2.0] - 2026-06-22

### Added
- **language:** Added a `/speech` endpoint to convert text into spoken audio.
- Added a custom global exception handler for the `405 Method Not Allowed` error.
- Created a `/clear-request-logs` endpoint in `server.py` that automatically deletes request logs from the database on the 1st of every month.

### Changed
- Added new dependencies.

### Documentation
- Updated the documentation with the new endpoint `/speech` under the `language` namespace utility.
- Enhanced consistency across documentation, providing the type of FastAPI response (e.g. JSONResponse, StreamingResponse, etc.).
- Added the `405 Method Not Allowed` error to the `3_global_error_handling.md` file.
- Updated the documentation with the new endpoint `/clear-request-logs` in the `server.py` file.

## [1.1.0] - 2026-06-20

### Added
- Introduced the `/language` utility namespace under the `/v1` prefix.
- **language:** Added a `/dictionary` endpoint to query words via an external API.
- Added a custom global exception handler for `RequestValidationError` to return structured, detailed data validation diagnostics.

### Changed
- Added new dependencies and updated existing ones.

### Fixed
- Updated the favicon's location to an absolute file path.
- Fixed an error where requests weren't being logged in the case of unsuccessful requests.
- Modified the `init_pool` function in `app/database.py` to raise database exceptions instead of silently dropping operations.

### Performance
- Reduced response time by injecting security headers into every response via the `.update()` method instead of manual for loop iteration.
- Logs detailed traceback information in case of an error to the database.

### Documentation
- Updated the hyperlink to the documentation in `README.md`.
- Updated `CREDITS.md` to reflect new dependencies.
- Completely updated all API endpoints with standardized documentation for v1.1.0, including explicit "Possible Exceptions" breakdowns and error states.

## [1.0.0] - 2026-06-19

### Changed
- Cleaned up and updated dependencies to latest versions.

### Refactored
- Set the security headers as a global dictionary. Response security headers will be set via a loop.
- Migrated the database connection layer and telemetry pipeline to a non-blocking asynchronous architecture.
- Implemented a telemetry pre-calculation middleware to parse incoming requests.

### Documentation
- Finalized `README.md` structure with numbered sections and updated content. 
- Updated `CREDITS.md` to cleanly document all 6 primary core backend dependencies.
- Finalized the comprehensive API documentation under `/docs` for the official `v1.0.0` release.

## [0.8.0] - 2026-06-16

### Added
- Implemented a real-time database connectivity check in the `/health` endpoint to monitor connection pool status.

### Changed
- Improved the error response metadata for the universal exception handler in `server.py`.
- Standardized the 404 error response metadata to include request paths and documentation linked for improved developer experience.
- Updated API metadata and reconfigured documentation paths.
- Updated dependencies to latest versions.
- Optimized asynchronous database request logging by shifting to native ASGI lifecycle background tasks.

### Refactored
- Improved some logging messages.
- Centralized duplicated database connection exception handling into a single helper function `_handle_db_exception`.

### Documentation
- Refined the project description to better reflect the API's general-purpose utility nature.
- Populated the `README.md` file with project overview and setup instructions.

## [0.7.0] - 2026-04-05

### Changed
- Migrated the core API architecture to a versioned structure by implementing `APIRouter` with a `/v1` global prefix.
- Standardized application-wide logging formats for warnings and errors.

### Refactored
- Modularized the `SlowAPI` rate-limiting logic into a dedicated `app/rate_limiter.py` module to eliminate circular dependency issues and improve code maintainability.

### Performance
- Reduced API latency by migrating Vercel functions to the `sin1` (Singapore) region, ensuring physical proximity to the Neon database cluster.

## [0.6.1] - 2026-04-04

### Fixed
- Improved API stability by adding automated recovery for database connection drops, ensuring successful logging even after periods of inactivity or serverless cold starts.

## [0.6.0] - 2026-04-04

### Added
- Added a centralized database initialization sequence to manage table creation
at application startup, improving request-time performance.
- Enhanced API telemetry by implementing detailed request logging, capturing client metadata (IP, User-Agent, Origin, Path) and infrastructure diagnostics (Vercel Execution ID, HTTP Version).

### Changed
- Updated core database identifiers and local environment configurations.
- Optimized request logging by migrating to an asynchronous threading model, significantly reducing end-to-end response latency.
- Improved API internal efficiency and stability by implementing database connection pooling, preventing connection exhaustion during high traffic.

## [0.5.0] - 2026-04-04

### Added
- Implemented request logging for API requests.
- New `/health` endpoint for performing health checks.
- Implemented universal exception handling with detailed error logging.

### Changed
- Updated `requirements.txt` to include `python-dotenv` and `psycogp2-binary`.

## [0.4.0] - 2026-04-04

### Added
- Implemented global middleware to inject security headers into every API response.
- Added a dedicated exception handler for `404 Not Found` errors.
- Integrated static file handling for `favicon.ico` to improve browser branding and eliminate 404 noise in server logs.
- Created `CREDITS.md` to acknowledge open-source libraries and external service providers.

### Changed
- Moved `utils.py` and `schemas.py` (models) into the `/app` directory for a better structure.
- Renamed the rate limiting exception handler for better code readability.

### Removed
- Removed `response_time_ms` from the `APIResponse` model.
- Updated `.gitignore` to ensure `venv/` is excluded from version control.

## [0.3.0] - 2026-04-03

### Added
- Integrated `SlowAPI` to enforce a 60 RPM limit across all endpoints.
- Added `CORSMiddleware` to allow public cross-origin requests.
- Added a permanent `rate_limit` key to the `meta` object in the `send_response` helper.

### Changed
- Overrode the default `RateLimitExceeded` response to strictly follow the `APIResponse` JSON model instead of plain text.
- Updated `requirements.txt` to include `slowapi`.

### Security
- Implemented **HTTP 429** status codes with structured JSON payloads for rate-limit enforcement.

## [0.2.0] - 2026-04-03

### Added
- Implemented a centralized `send_response` helper function for unified JSON output.
- Integrated HTTP middleware to automatically calculate `response_time_ms`.
- Added ISO 8601 UTC timestamps and full UUID-based `request_id` to all responses.
- Expanded `APIResponse` schema to include precision metadata and status codes.

## [0.1.0] - 2026-04-03

### Added
- Initialized FastAPI server entry point in `server.py`.
- Defined a standardized `APIResponse` schema in `schema.py` for predictable
JSON output.
- Implemented strict dictionary defaults (`{}`) for `data` and `meta` fields to
ensure frontend stability.
- Configured deployment settings for Vercel via `vercel.json`.
- Added project metadata including `LICENSE.txt` (Apache 2.0) and `.gitignore`.
- Established `requirements.txt` with core dependencies (FastAPI, Pydantic).

---
[1.4.0]: https://github.com/anikethchavare/api.anikethchavare.com/releases/tag/v1.4.0
[1.3.2]: https://github.com/anikethchavare/api.anikethchavare.com/releases/tag/v1.3.2
[1.3.1]: https://github.com/anikethchavare/api.anikethchavare.com/releases/tag/v1.3.1
[1.3.0]: https://github.com/anikethchavare/api.anikethchavare.com/releases/tag/v1.3.0
[1.2.2]: https://github.com/anikethchavare/api.anikethchavare.com/releases/tag/v1.2.2
[1.2.1]: https://github.com/anikethchavare/api.anikethchavare.com/releases/tag/v1.2.1
[1.2.0]: https://github.com/anikethchavare/api.anikethchavare.com/releases/tag/v1.2.0
[1.1.0]: https://github.com/anikethchavare/api.anikethchavare.com/releases/tag/v1.1.0
[1.0.0]: https://github.com/anikethchavare/api.anikethchavare.com/releases/tag/v1.0.0
[0.8.0]: https://github.com/anikethchavare/api.anikethchavare.com/releases/tag/v0.8.0
[0.7.0]: https://github.com/anikethchavare/api.anikethchavare.com/releases/tag/v0.7.0
[0.6.1]: https://github.com/anikethchavare/api.anikethchavare.com/releases/tag/v0.6.1
[0.6.0]: https://github.com/anikethchavare/api.anikethchavare.com/releases/tag/v0.6.0
[0.5.0]: https://github.com/anikethchavare/api.anikethchavare.com/releases/tag/v0.5.0
[0.4.0]: https://github.com/anikethchavare/api.anikethchavare.com/releases/tag/v0.4.0
[0.3.0]: https://github.com/anikethchavare/api.anikethchavare.com/releases/tag/v0.3.0
[0.2.0]: https://github.com/anikethchavare/api.anikethchavare.com/releases/tag/v0.2.0
[0.1.0]: https://github.com/anikethchavare/api.anikethchavare.com/releases/tag/v0.1.0
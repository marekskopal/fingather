# Changelog

All notable changes to fingather are documented here.

The format is based on [Keep a Changelog](https://keepachangelog.com/en/1.1.0/),
and this project adheres to [Semantic Versioning](https://semver.org/spec/v2.0.0.html).

## [Unreleased]

## [1.18.5] - 2026-12-25
### Changed
- The backend image runs on FrankenPHP 1.14.3. Requires rebuilding the backend image.
- Upgraded marekskopal/router to 2. Conflicting or invalid routes now fail when the router is built instead of when a request is dispatched.
- Upgraded Composer/pnpm dependencies and Docker images, including Angular 22.3.4, Angular Material 22.3.5, predis 3.8.2, phpseclib 4.0.5 and Buggregator 2.23.0.

## [1.18.4] - 2026-12-18
### Changed
- The backend image runs on PHP 8.5.14 (FrankenPHP 1.14.2). Requires rebuilding the backend image.
- Upgraded predis to 3. `contributte/redis` tracks its `dev-master` branch until a release supports predis 3.
- Upgraded marekskopal/twelvedata to 2, @analogjs/vite-plugin-angular to 3 and stylelint to 18.
- Upgraded Composer/pnpm dependencies and Docker images, including Angular 22.3.3, Guzzle 8.8, Symfony 8.2, Node 26.15.1, nginx 1.31.11, Redis 8.12.2 and RabbitMQ 4.4.2.
### Fixed
- The frontend lint script checks every SCSS file; it used to check only `src/styles/styles.scss`. The existing style violations are fixed.
### Security
- Upgraded dependencies with published security advisories: predis 3.8.1, Guzzle 8.8.1, Symfony Mailer and Mime 8.2.2, laminas-diactoros 3.10.2, league/csv 9.31.1 and phpseclib 4.0.4.

## [1.18.3] - 2026-11-19
### Changed
- MariaDB runs on 12.3 (from 11.8). The `db` service sets `MARIADB_AUTO_UPGRADE`, so the existing data directory is upgraded on the first start; back up the database before deploying.
- The frontend image builds on Node 26 (LTS), and CI runs on Node 26.
- The backend image runs on PHP 8.5.13 (FrankenPHP 1.13.6). Requires rebuilding the backend image.
- Upgraded nette/caching to 4, apexcharts to 8 and jsdom to 31.
- Upgraded Composer/pnpm dependencies and Docker images, including Angular 22.3.0, mcp/sdk 0.10, nginx 1.31.9, Redis 8.10.3 and RabbitMQ 4.4.1.

## [1.18.2] - 2026-10-21
### Changed
- The backend image runs on PHP 8.5.12 (FrankenPHP 1.13.1), which includes critical upstream fixes. Requires rebuilding the backend image.
- Upgraded Composer/pnpm dependencies and Docker images, including Angular 22.2.3, mcp/sdk 0.9, Node 24.22, nginx 1.31.7 and RabbitMQ 4.4.

## [1.18.1] - 2026-10-10
### Fixed
- Transactions with a broker and stock splits failed to load after the ORM 2.0 upgrade, and saving a transaction could drop its broker. Fixed by upgrading `marekskopal/orm` to 2.0.2.

## [1.18.0] - 2026-10-10
### Changed
- The backend runs on `marekskopal/orm` 2.0 (and `orm-migrations` 2.0). Updates write only the columns that changed, saving an unchanged entity costs no query, lazy relations load in batches instead of one query per row, prepared statements are reused per connection, and the database connection opens on the first query.
- The ORM schema is dumped to `backend/var/orm-schema.php` during the backend image build (`bin/console orm:schema-dump`) and loaded from there under opcache, instead of being built from entity attributes and cached in memcached. Without the file the schema is built at process start, so entity changes no longer need a memcached flush. Requires rebuilding the backend image; the old `Orm` memcached entry is no longer read and expires on its own.
- Upgraded Composer/pnpm dependencies and Docker images, including Angular 22.2.2, apexcharts 7.9 and PHPStan 2.3.

## [1.17.1] - 2026-09-27
### Changed
- API keys rejected by the broker (e.g. a revoked Trading212 key) now pause the automatic import instead of failing every day. The API keys page shows a warning, and saving the key again resumes the import. Requires running the database migrations.
- Upgraded Composer/pnpm dependencies and Docker images, including apexcharts 7, vitest 5 and Adminer 6.
- ext-decimal is pinned to 1.5.3 in the production and CI images.
### Fixed
- A transient TwelveData error (5xx or network) for one ticker no longer aborts the whole portfolio warmup.
- Ticker logos whose download URL returns 404 no longer log PHP warnings.
- Dividend calendar no longer fails when TwelveData returns an unparseable response for a ticker.
- Coinbase import skips fiat deposit/withdrawal rows and imports ETH2 staking income as ETH instead of dropping it.
- Imported numeric values with excess precision are truncated instead of logging data-loss warnings.
- Header-only CSV imports are skipped instead of logging a mapper error.
- Watched assets without any price history no longer break the assets list.

## [1.17.0] - 2026-06-27
### Changed
- Upgraded the frontend to Angular 22 and refreshed Composer/pnpm dependencies and Docker images.
- Containers now expose readiness healthchecks and service startup is gated on dependencies being healthy.
### Fixed
- Corrected the Docker Compose dependency direction so the proxy starts after the services it routes to.

## [1.16.0] - 2026-06-23
### Changed
- MCP server is now served at `/mcp` instead of `/api/mcp`.
- Upgraded Docker images and Composer/pnpm dependencies.
### Fixed
- Most-used tickers query corrected for ORM 1.2.0.

## [1.15.3] - 2026-06-13
### Security
- Secret values (database, Stripe, encryption, JWT and external API keys, request authorization tokens) are now masked in error logs instead of being written in plaintext.

## [1.15.2] - 2026-06-07
### Changed
- XTB importer now supports both the new single-sheet "Cash Operations" export and the legacy four-sheet layout.
### Fixed
- Czech translation of "Upcoming Dividends" on the dividends page.

## [1.15.1] - 2026-05-16
### Changed
- Tax optimization summary cards now sit side-by-side on tablet and wider; empty buckets are no longer rendered.

## [1.15.0] - 2026-05-12
### Added
- Risk analysis on the history page: volatility, max drawdown, Sharpe ratio, beta-to-benchmark, and a correlation heatmap across holdings.
### Changed
- Import Mappings list uses the shared asset-display component.
- Upgraded Docker images.
- Frontend lint now fails on warnings.
### Fixed
- Donut chart tooltip values now include the percent symbol.

## [1.14.0] - 2026-05-11
### Added
- Tax optimization page with tax-loss harvesting suggestions and cost-basis (FIFO/LIFO/average) comparison; per-portfolio tax settings.
- Slovakia and Germany tax jurisdictions with annual allowances; Czech Republic CZK 100,000 gross-proceeds exemption backfilled.
- Reusable skeleton loading table for opened, closed, and watched asset list tabs.
### Changed
- Asset list switchers moved into the tab row.

## [1.13.0] - 2026-05-09
### Added
- Time-Weighted Return (TWR) and Money-Weighted Return (MWR / XIRR) on the dashboard, accessed via a switcher on the gain/loss card.
### Changed
- Asset detail page hides About, DCF, and Fundamentals cards when their data is unavailable.

## [1.12.0] - 2026-05-08
### Added
- DCF (discounted cash flow) valuation calculator with assumptions, history points, and per-ticker valuation view.
### Fixed
- Backend coding-style violations across DCF DTOs and tests.

## [1.11.0] - 2026-05-07
### Changed
- Price alert notification dispatch moved to async RabbitMQ handler.
### Fixed
- Frontend build on pnpm 11.

## [1.10.0] - 2026-05-03
### Added
- DCA plan proxy assets.
- AUTHORIZATION_TOKEN_KEY length validation.
### Changed
- Backend CI now runs inside production-like Docker image.
### Fixed
- Chart formatting.

## [1.9.0] - 2026-04-30
### Added
- Admin impersonation via secure JWT-based "switch to user".
- Monte Carlo P10/P50/P90 bands on DCA projections.
- Delete option for user warmup.
### Fixed
- XTB import dropping partial open/close trades.
- XTB sell prices reflecting cost basis instead of sale price.
- XTB dividend tax pairing dropping taxes when rows aren't adjacent.
- XTB ticker resolution now scoped by country to avoid same-symbol collisions.
- Transaction edit back button when opened from asset detail.

## [1.8.1] - 2026-04-29
### Added
- GitHub Actions CI for backend, frontend, and e2e.
### Changed
- Backend unit-test coverage raised from 27% to 33%.
### Fixed
- Playwright/CI tooling reliability (timeouts, build optimisation, port readiness, baseURL).

## [1.8.0] - 2026-04-23
### Added
- 7 new MCP tools for richer AI portfolio discussions.

## [1.7.0] - 2026-04-18
### Changed
- MCP server authentication migrated from API key to OAuth 2.1 + PKCE.
### Fixed
- Encrypted API key handling.

## [1.6.1] - 2026-04-15
### Fixed
- N+1 in asset listing endpoints (eager-loaded ticker relations).
- Trading212 API integration (reapplied after temporary revert).

## [1.6.0] - 2026-04-06
### Added
- API key encryption.
- MCP server (initial implementation).
- Adminer basic auth.
### Fixed
- Trading212 API.
- Security hardening (alert innerHTML, php config).

## [1.5.1] - 2026-04-03
### Fixed
- FIFO partial-lot realised gain overcounting.
- Average price now uses volume-weighted (VWAP) calculation.
- Dividend tax distribution across multiple dividends on the same date.
- Interannual per-annum using year period instead of total lifetime.
### Changed
- BenchmarkDataCalculator made readonly (instance-level cache removed).
- FIFO lot matching extracted into FifoLotMatcher.

## [1.5.0] - 2026-03-28
### Added
- Card loading skeleton.
### Fixed
- Portu import.
- Transactions ordering.
- Alert styles, button colours, translations.

## [1.4.0] - 2026-03-25
### Added
- Goal reachability indicator.

## [1.3.0] - 2026-03-21
### Added
- CalculatorUtils helper.
- Service providers layer (refactored to interfaces).
- Params builder.
### Changed
- File response refactored to stream.
### Fixed
- TwelveData rate-limit retry.
- Alert destroy, refresh-token observable.

## [1.2.1] - 2026-03-18
### Added
- Error interceptor.
- Localization tests.
### Fixed
- TaxReportCalculator performance.
- Environment variable validation.
- Password validation, translations.

## [1.2.0] - 2026-03-15
### Added
- Strategy rebalancing calculator.
- Password requirements.
- E2E test infrastructure (Playwright + makefile + onboarding test).
- Email translations.
### Fixed
- Email styling and translation issues.

## [1.1.0] - 2026-03-09
### Added
- Password reset flow.
- Broker support.
- Improved monthly emails.
### Changed
- localStorage refactored into StorageService.
- Forms refactored to FormGroup.
- HTTP interceptor refactored.

## [1.0.0] - 2026-03-03
Initial milestone — pre-existing baseline. No prior release notes.

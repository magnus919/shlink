# AGENTS.md — Shlink

A self-hosted PHP URL shortener built on laminas/mezzio with Doctrine ORM.

This file provides project-specific context for AI coding agents. It complements the human-oriented [DEVELOPING.md](./DEVELOPING.md) and the full [documentation](https://shlink.io/documentation/).

## Quick Start

```bash
# 1. Copy dev config
cp config/params/shlink_dev_env.php.dist config/params/shlink_dev_env.php

# 2. Start Docker environment
docker compose up -d

# 3. Create database and run migrations
./indocker bin/cli db:create
./indocker bin/cli db:migrate

# 4. Generate an API key
./indocker bin/cli api-key:generate
```

The `./indocker` helper script runs commands inside the main Docker container. All composer and CLI commands go through it.

## Branch Strategy

- **`develop`** — active development branch. **This is the base for all PRs.**
- **`main`** — release branch. Do not target PRs here.

Always branch from `develop`:

```bash
git fetch origin develop
git checkout -b fix/description origin/develop
```

## Running Tests

All tests run inside Docker via `./indocker`.

### Code Quality

```bash
./indocker composer cs       # PHPCS (Shlinkio coding standard)
./indocker composer cs:fix   # Auto-fix coding style
./indocker composer stan     # PHPStan static analysis
./indocker composer openapi:validate  # Validate OpenAPI spec
```

### Test Suites

```bash
# Unit tests (fast, no database needed)
./indocker composer test:unit

# Database integration tests (runs against all engines — slow)
./indocker composer test:db

# Single database engine (preferred for quick checks):
./indocker composer test:db:sqlite
./indocker composer test:db:mysql
./indocker composer test:db:maria
./indocker composer test:db:postgres
./indocker composer test:db:ms

# API E2E tests (Postgres, RoadRunner)
./indocker composer test:api

# CLI E2E tests (MariaDB)
./indocker composer test:cli

# Everything at once (CI equivalent)
./indocker composer ci
```

**Minimum before any PR:** `cs` + `stan` + `test:unit` + `test:db:sqlite`.

## Commit Conventions

Use plain descriptive English in the imperative mood. **No Conventional Commit prefixes** (`feat:`, `fix:`, etc.).

```
Fix type definition of ShortUrlsParams::itemsPerPage
Add ADR file for migration to cuyz/valinor for request mapping
Update to laminas/laminas-servicemanager 4
Use valinor to validate and map short URL creation
```

Reference issues by number where relevant.

## Pull Request Conventions

- **Target**: `develop` branch
- **PRs are welcome from forks** — use the fork-based workflow
- **One PR per logical change** — don't mix bugfixes with features
- **Run tests locally first** — don't rely on CI alone
- **Do not force-push** after a reviewer has started reviewing

### PR Checklist

Before opening a PR:
- [ ] Branched from `develop`
- [ ] `composer cs` passes (code style)
- [ ] `composer stan` passes (static analysis)
- [ ] `composer test:unit` passes
- [ ] `composer test:db:sqlite` passes (or relevant integration suite)
- [ ] Commit messages follow the project's plain-English style
- [ ] CHANGELOG updated under `[Unreleased]`

## Project Architecture

### Structure

```
module/
├── Core/     # Domain logic, entities, repository, services
├── CLI/      # Console commands (laminas-cli)
└── Rest/     # REST API controllers and middleware (mezzio)
```

### Key Technologies

| Layer | Technology |
|-------|-----------|
| Framework | laminas/mezzio (PSR-15/PSR-7) |
| DI | laminas-servicemanager |
| ORM | Doctrine ORM 3.x + DBAL 4.x |
| Config | laminas-config-aggregator |
| Validation/Mapping | cuyz/valinor |
| Database | MySQL, MariaDB, PostgreSQL, MSSQL, SQLite |
| Runtime | RoadRunner / FrankenPHP / nginx+php-fpm |

### Configuration

Every module has a `ConfigProvider` class that registers its services, routes, and config. These are aggregated by `config/config.php`.

## Coding Standards

- **PHPCS**: Custom `Shlinkio` standard defined in `phpcs.xml`
- **PHPStan**: Configured in `phpstan.neon` — must pass at project's configured level
- **Generating API keys for testing**: `./indocker bin/cli api-key:generate`
- **Swagger UI**: Available at `http://localhost:8005` in dev environment

## Dependency Notes

- PHP 8.4+ required
- The project uses [shlink-common](https://github.com/shlinkio/shlink-common) for shared functionality
- Docker is the only hard system dependency for development

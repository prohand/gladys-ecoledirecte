# Changelog

All notable changes to this integration are documented here. The format follows
[Keep a Changelog](https://keepachangelog.com/en/1.1.0/) and the project uses
[semantic versioning](https://semver.org/), bumped by the Release workflow.

## [Unreleased]

## [1.1.4] - 2026-12-22

- Maintenance release, no functional change.

## [1.1.3] - 2026-11-16

- Maintenance release, no functional change.

## [1.1.2] - 2026-11-16

- Update `@gladysassistant/integration-sdk` to 0.16.1 (security update).

## [1.1.1] - 2026-11-16

- Maintenance release, no functional change.

## [1.1.0] - 2026-10-25

### Added

- Catalog search keywords (EcoleDirecte, vie scolaire, collège, lycée…) and the country (France) in the manifest, so the Gladys catalog finds the integration and shows it to French instances.

### Changed

- Requires Gladys 5.3.0 or later (the version that accepts the catalog keywords and countries).
- `@gladysassistant/integration-sdk` 0.16.
- The release workflow runs the store admission checks once the image is published; the pull request checks skip the image only.

## [1.0.3] - 2026-10-23

### Fixed

- Security question refused with "Token invalide !": the question is now asked with the `2FA-Token` that EcoleDirecte sends with code 250, and the tokens are read from the response headers first, as the web app does (#4).
- Login after answering the security question: it keeps the session of the question and sends the `cn`/`cv` pair at the top level as well as in `fa`, as the web app does.
- Login closer to the current web app: a fresh GTK before every login POST, `isReLogin`, an empty `fa` list when no pair is saved, and API version 4.101.4. This should clear "Identifiant et/ou mot de passe invalide !" answers given to valid credentials (#4).

## [1.0.2] - 2026-10-23

- Maintenance release, no functional change.

## [1.0.1] - 2026-10-14

### Added

- EcoleDirecte connection with a parent or a student account: GTK cookie, token renewal, and the security question (double authentication) answered from the Configuration screen, its answer kept in `/data` for the next starts.
- One device per child: general average, last grade (number and text), homework for tomorrow, homework to do, next lesson, absences, delays and unread messages.
- Scene triggers (Gladys 5.1+): new grade, new homework, new absence or delay, lesson cancelled, new message.
- Scene actions (Gladys 5.1+): refresh EcoleDirecte, get the homework of a day, get the timetable of a day (first start, last end, cancelled lessons).
- Dashboard widgets (Gladys 5.1+): school overview, homework, timetable.
- Cloud transport badge per child (cloud, or unreachable after a failed sync).
- English, French, German and Spanish texts (configuration screen, messages, widgets, documentation).
- `SECURITY.md`, `CHANGELOG.md` and `CLAUDE.md`.
- CI (format, lint, tests on Node 22 and 24, store checks and Docker build on pull requests), UI-driven Release workflow, multi-arch image build, GitHub Releases and Dependabot.

[Unreleased]: https://github.com/prohand/gladys-ecoledirecte/compare/v1.1.4...HEAD
[1.1.4]: https://github.com/prohand/gladys-ecoledirecte/compare/v1.1.3...v1.1.4
[1.1.3]: https://github.com/prohand/gladys-ecoledirecte/compare/v1.1.2...v1.1.3
[1.1.2]: https://github.com/prohand/gladys-ecoledirecte/compare/v1.1.1...v1.1.2
[1.1.1]: https://github.com/prohand/gladys-ecoledirecte/compare/v1.1.0...v1.1.1
[1.1.0]: https://github.com/prohand/gladys-ecoledirecte/compare/v1.0.3...v1.1.0
[1.0.3]: https://github.com/prohand/gladys-ecoledirecte/compare/v1.0.2...v1.0.3
[1.0.2]: https://github.com/prohand/gladys-ecoledirecte/compare/v1.0.1...v1.0.2
[1.0.1]: https://github.com/prohand/gladys-ecoledirecte/releases/tag/v1.0.1

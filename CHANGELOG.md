# Changelog

## [0.6.1](https://github.com/MarcelRoozekrans/MailPeek/compare/v0.6.0...v0.6.1) (2026-12-12)


### Bug Fixes

* **deps:** update MimeKit and MailKit to v5 ([#244](https://github.com/MarcelRoozekrans/MailPeek/issues/244)) ([119b686](https://github.com/MarcelRoozekrans/MailPeek/commit/119b68661fb4f82f7ea75e7f3402bb195bd56191))

## [0.6.0](https://github.com/MarcelRoozekrans/MailPeek/compare/v0.5.2...v0.6.0) (2026-12-12)


### ⚠ BREAKING CHANGES

* the net8.0 and net9.0 target frameworks are removed from MailPeek, and net9.0 from MailPeek.Hosting.Aspire. Projects on .NET 8 or 9 stay on the 0.5.x line.

### Features

* add .NET 11 target ([4b5981c](https://github.com/MarcelRoozekrans/MailPeek/commit/4b5981c9bd1acdb82d181a9b304c8cbc775f41ee))
* target net10.0 and net11.0, drop net8.0 and net9.0 ([#266](https://github.com/MarcelRoozekrans/MailPeek/issues/266)) ([0c80010](https://github.com/MarcelRoozekrans/MailPeek/commit/0c80010789a333b1260e6c9e0bf140ec9fe4a6de))


### Bug Fixes

* embed PDBs so Go to Definition shows the package source ([098d773](https://github.com/MarcelRoozekrans/MailPeek/commit/098d773995b64a1857c87e2622df9f3219511f3f))

## [0.5.2](https://github.com/MarcelRoozekrans/MailPeek/compare/v0.5.1...v0.5.2) (2026-04-15)


### Bug Fixes

* remove premature NuGet push from CI to prevent stale stable packages ([2085af7](https://github.com/MarcelRoozekrans/MailPeek/commit/2085af7ba8dde2806d00abb0b2a3c360e7c887dd))

## [0.5.1](https://github.com/MarcelRoozekrans/MailPeek/compare/v0.5.0...v0.5.1) (2026-04-13)


### Bug Fixes

* address PR review comments on CID image handling ([db740cd](https://github.com/MarcelRoozekrans/MailPeek/commit/db740cd49e36eb3ae8ce54a7d6574c3a640ae673))
* suppress HLQ005 on Assert.Single (xUnit assertion, not LINQ) ([59d7ebb](https://github.com/MarcelRoozekrans/MailPeek/commit/59d7ebbd86a5082ee78edbe1d75297daa9cc9e27))

## [0.5.0](https://github.com/MarcelRoozekrans/MailPeek/compare/v0.4.1...v0.5.0) (2026-03-20)


### Features

* add NuGet publish on release ([b9657d0](https://github.com/MarcelRoozekrans/MailPeek/commit/b9657d013557c45c2a0fe4471dd5edb770d182bf))
* add NuGet publish on release ([b59ca97](https://github.com/MarcelRoozekrans/MailPeek/commit/b59ca9703e5bf03cd7bd5ba51b53ac011f058bbc))

## [0.4.1](https://github.com/MarcelRoozekrans/MailPeek/compare/v0.4.0...v0.4.1) (2026-03-11)


### Bug Fixes

* prevent tab bar overflow on mobile detail view ([01e9364](https://github.com/MarcelRoozekrans/MailPeek/commit/01e936440acb9df9be46fc74b048a3ed40d480ff))

## [0.4.0](https://github.com/MarcelRoozekrans/MailPeek/compare/v0.3.0...v0.4.0) (2026-03-11)


### Features

* add bulk delete and sortable column headers ([d65b4a5](https://github.com/MarcelRoozekrans/MailPeek/commit/d65b4a5df8212b675f9077674167a19060bd1f09))
* add bulk-delete API endpoint with hub notification ([777537b](https://github.com/MarcelRoozekrans/MailPeek/commit/777537b98e7a6bc1481ae4af062b8ced693eabcf))
* add checkbox bulk delete and sortable column headers to dashboard ([a2592e2](https://github.com/MarcelRoozekrans/MailPeek/commit/a2592e22817d06a6f48fe1a1583ec8a6707ceaa8))
* add sort query params to API and update README ([7f3a7c6](https://github.com/MarcelRoozekrans/MailPeek/commit/7f3a7c6bb3d1d446fb509304b42ea08ebd41269c))

## [0.3.0](https://github.com/MarcelRoozekrans/MailPeek/compare/v0.2.0...v0.3.0) (2026-03-10)


### Features

* add IsRead property and PUT /api/messages/{id}/read endpoint ([ec85868](https://github.com/MarcelRoozekrans/MailPeek/commit/ec85868b2ccbdbdfdddf50e61e2156ea17fc0329))
* add link checking service, API, and Links tab UI ([4349c26](https://github.com/MarcelRoozekrans/MailPeek/commit/4349c2612623459d6415fb0df958a5f9b81590f9))
* add plus-addressing auto-tagging and tag pills UI ([e371c45](https://github.com/MarcelRoozekrans/MailPeek/commit/e371c450fcea038bc24fa3c8fcd07d5293b00df5))
* add read/unread UI and browser notifications ([9c307b9](https://github.com/MarcelRoozekrans/MailPeek/commit/9c307b93bc754f7fe53121e6bebe9ef9c1918a82))
* add read/unread, notifications, tagging, link checking, and webhooks ([7b522b4](https://github.com/MarcelRoozekrans/MailPeek/commit/7b522b4b574b566c39258a3bb97b924850a3c744))
* add Tags to models, SetTags to store, and tag API endpoints ([0890545](https://github.com/MarcelRoozekrans/MailPeek/commit/08905457078f8672e76bafde1448a7f970a92fbb))
* add webhook support with fire-and-forget notifications ([3320dfe](https://github.com/MarcelRoozekrans/MailPeek/commit/3320dfecfb5b239f7058dbdbbdae5be727944163))


### Bug Fixes

* allow configuring new options in connection-string AddMailPeek overload ([ea3693f](https://github.com/MarcelRoozekrans/MailPeek/commit/ea3693fde625b38c8a6883c1109e23ca464f4dfa))

## [0.2.0](https://github.com/MarcelRoozekrans/MailPeek/compare/v0.1.0...v0.2.0) (2026-03-10)


### Features

* add .NET Aspire hosting integration ([cdb77fd](https://github.com/MarcelRoozekrans/MailPeek/commit/cdb77fd2458714b683d468fa84e978979031d854))
* add AddMailPeek extension for Aspire AppHost ([17e7586](https://github.com/MarcelRoozekrans/MailPeek/commit/17e75862257cd5b85e68f5dda745388afb60e1fc))
* add connection-string overload for Aspire integration ([7d61cee](https://github.com/MarcelRoozekrans/MailPeek/commit/7d61cee1f5a4bcd2c37d9d94d13cf49be9d01553))
* add MailPeekResource for Aspire hosting ([05e80e5](https://github.com/MarcelRoozekrans/MailPeek/commit/05e80e5a19473b0e732e38ead53299776737220a))

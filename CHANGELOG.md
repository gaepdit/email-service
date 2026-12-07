# Changelog

## [1.6.0] - 2026-12-07

- Added support for .NET 11.
- Removed support for .NET 8 & 9.
- (.NET 10 is still supported.)

## [1.5.2] - 2026-10-14

- Updated dependencies.

## [1.5.1] - 2026-07-21

- Updated NuGet packages.

## [1.5.0] - 2026-05-04

- Email recipients (and CC recipients) can now be formatted with display names. For example,
  `"User Name <user.name@example.com>"`.

## [1.4.2] - 2026-04-15

- Updated NuGet packages.

## [1.4.1] - 2026-02-10

- Fixed a bug where an exception was thrown when a client application left the sender email null when creating a new
  message. It now uses the default sender as intended.

## [1.4.0] - 2026-01-07

- Added support for .NET 10.

## [1.3.0] - 2025-11-26

- **Breaking change:** Async SMTP operations are now awaited allowing for appropriate capture of any exceptions.
- **Breaking change:** Email addresses are now validated when creating an email message. Invalid addresses will throw
  an `ArgumentException`.

## [1.2.0] - 2025-06-02

- **Breaking change:** The Email Log DB entity, repository interface, and associated setting have all been removed. The
  benefit of having these items in the package was negligible. Any desired email logging will need to be independently
  implemented by each client application. If your app relied on these items, you can find the originals here and copy
  them to your own codebase:

    - [EmailLog](https://github.com/gaepdit/email-service/blob/388fb6f29525a3930ba8a5e88ea83f192fdcc1ae/src/EmailService/EmailLogRepository/EmailLog.cs)
    - [IEmailLogRepository](https://github.com/gaepdit/email-service/blob/388fb6f29525a3930ba8a5e88ea83f192fdcc1ae/src/EmailService/EmailLogRepository/IEmailLogRepository.cs)

## [1.1.1] - 2025-06-02

- Fixed: Audit emails were formatted incorrectly for emails with no HTML body.

## [1.1.0] - 2025-01-28

- Target .NET 8 & 9.
- Fixed: Email sender was truncated more than required when saving to the repository.

## [1.0.0] - 2024-12-04

_Initial release._

[1.0.0]: https://github.com/gaepdit/email-service/releases/tag/v1.0.0
[1.1.0]: https://github.com/gaepdit/email-service/releases/tag/v1.1.0
[1.1.1]: https://github.com/gaepdit/email-service/releases/tag/v1.1.1
[1.2.0]: https://github.com/gaepdit/email-service/releases/tag/v1.2.0
[1.3.0]: https://github.com/gaepdit/email-service/releases/tag/v1.3.0
[1.4.0]: https://github.com/gaepdit/email-service/releases/tag/v1.4.0
[1.4.1]: https://github.com/gaepdit/email-service/releases/tag/v1.4.1
[1.4.2]: https://github.com/gaepdit/email-service/releases/tag/v1.4.2
[1.5.0]: https://github.com/gaepdit/email-service/releases/tag/v1.5.0
[1.5.1]: https://github.com/gaepdit/email-service/releases/tag/v1.5.1
[1.5.2]: https://github.com/gaepdit/email-service/releases/tag/v1.5.2
[1.6.0]: https://github.com/gaepdit/email-service/releases/tag/v1.6.0

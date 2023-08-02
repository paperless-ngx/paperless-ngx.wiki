## Breaking Changes

### Dropping ARMv7

- No more need to custom build packages for the Docker image
- Allows updating cryptography, scipy and probably more
- Allows updating the Python version (to at least 3.10)

### Removing GPG / Encryption

- Encrypting documents unsupported since 0.9, many years ago
- Provides no benefit
- Does still linger in the code base here and there

### Update minimum Python to 3.9+

- `scipy` no longer builds for 3.8 anyway
- Add testing/support for 3.11
- Support last 3 versions of Python seems sufficient

## Context Managers

Updating the consumer and maybe the parsers to be context managers.
- allows them to be used in `with` statements, persist some values until the exit
- Single location to clean up temporary directories.
- allow a connection to a server to be maintained throughout the life, which would slightly shorten connections to Tika

## Migration to s6-overlay

- supervisord isn't meant to run as PID 1, S6 is
- s8 startup can be separated into independent units, with dependencies between them, which could slightly improve startup time
- Initial work done in https://github.com/paperless-ngx/paperless-ngx/tree/feature-s6-overlay

## Migration Squashing

- Faster initial migrations with squashed migrations
- Would require moving much/all of the manual code migration functions into other files or another module

## Import Standardization

Replace `from .x.y import z` with `from a.b.x.y import z`.  Just makes things standard, sorted, etc

## Integrate `apprise`

- all in one library for notifications across multiple services, from email to self hosted instances
- need to standardize what is notified and how it is tagged (ie always include `paperless-ngx`, and maybe a level like `warning`, `error`, etc)
- Probably the user provides a filepath to the config
- as much as possible, would likely want to persistent the client through a consumption, to prevent extra work

## External Services

- External OCR services, using an API, could provide more recent tesseract and ghostscript versions, potentially fixing issues faster than Debian updates (thinking Alpine)
- Is time consuming, so might need celery there?  And a database?
- fastapi could easily set this up
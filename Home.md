# Minority

Minority is a native macOS personal planning app built with SwiftUI and SQLite through GRDB. It is local-first: the core planning workflow stores data on the Mac and works without a network connection once the app is available. The interface supports English and Bahasa Indonesia, selected manually in Settings.

## Available planning workflow

The accepted WF-01 workflow lets you:

- Create Plans with a date range.
- Create Activities or link an existing Activity to a Plan without copying it.
- Explicitly create and view one-time scheduled occurrences.
- Reopen the app and see saved planning data.

## Project guide

This Wiki is a short orientation page. The repository documents are the source of truth for detailed scope, decisions, requirements, verification evidence, and release status:

- [README and development guide](https://github.com/farazzmaldi/Minority/blob/main/README.md)
- [Masterplan and roadmap](https://github.com/farazzmaldi/Minority/blob/main/docs/MASTERPLAN.md)
- [Requirements and acceptance criteria](https://github.com/farazzmaldi/Minority/blob/main/docs/REQUIREMENTS.md)
- [Decisions and architecture](https://github.com/farazzmaldi/Minority/blob/main/docs/DECISIONS.md)
- [Progress and verification evidence](https://github.com/farazzmaldi/Minority/blob/main/docs/PROGRESS.md)
- [Contributor and coding-agent rules](https://github.com/farazzmaldi/Minority/blob/main/AGENTS.md)

## Data and release status

The app stores its database locally. Backup, recovery, database-upgrade safety, and distribution readiness are tracked separately from feature implementation. Do not treat a successful build or the accepted WF-01 workflow as proof that the app is ready for public distribution or routine use with important personal data. Check the current project documents for verified status.

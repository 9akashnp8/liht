# All data lives on the phone; no server

Liht has one user with one Android phone, so the phone's local SQLite database is the only source of truth. There is no backend and no account. The watch reads and writes through the phone. Backups are automatic exports to a folder the user chooses, and history comes in by importing Hevy's CSV export.

## Considered Options

- **Local-first + self-hosted server** (openGym's approach): adds sync and web access, but a single user on a single phone barely needs either, and running a server is a permanent chore.
- **Cloud backend (Firebase/Supabase)**: sends personal data to a third party and creates a dependency, for no gain when there is one user.

## Consequences

Losing the phone without an export means losing data, so automatic export is a core feature, not an extra. Desktop access, such as planning meals on a laptop later, would need a new decision.

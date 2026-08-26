# SMTP Admin UI

A server-rendered Go web application for administering an SMTP mailbox database. Manage mail domains, mailbox users, and sessions through a clean, templated web interface.

## Quick Start

### Prerequisites
- Go 1.26.2+
- MariaDB / MySQL database
- A database with the schema from `docs/ddl.sql` and `docs/db_changes.sql`

### Development

```bash
# Build
go build ./...

# Run
go run .

# Test
go test ./...

# Vet
go vet ./...
```

The server runs on `:8080` by default. Connect your MariaDB instance via environment configuration (see `config/` for examples).

## Architecture

This is an early-stage project. The app is built with:

- **Language:** Go
- **Routing:** Standard library `net/http`
- **Templating:** Standard library `html/template` (server-rendered)
- **Database:** MariaDB via `database/sql` (no ORM)
- **Frontend:** Plain CSS, HTMX for partial updates when needed

See `CLAUDE.md` for target architecture and domain model details.

## Project Structure

```
├── cmd/                    # (planned) Entry points
├── internal/
│   ├── database/          # (planned) DB layer
│   ├── handlers/          # (planned) HTTP handlers
│   └── models/            # (planned) Data structures
├── ui/
│   ├── static/            # CSS, images
│   └── html/              # Templates
├── docs/                  # Database schema, wireframes
├── config/                # Configuration examples
└── main.go                # Current entry point (temporary)
```

## Domain Model

- **domain** — Mail domains with optional catch-all logins
- **mailbox_user** — Login accounts per domain with admin flag
- **mailbox** — Per-user mailboxes with IMAP-style flags
- **user_session** — Session storage and expiry tracking

All boolean-like columns use `VARCHAR(1)` with `'Y'`/`'N'` values.

## Development Notes

This project follows a "be lazy, be concise" philosophy:
- Implement only what's currently needed
- No premature abstractions or features
- Keep changes focused and minimal

See `CLAUDE.md` for detailed guidance and coding conventions.

## UI

Static wireframes in `docs/site/` define the intended pages:
- `login.html` — User login
- `domains.html`, `editdomain.html` — Domain management
- `cdusers.html`, `edituser.html` — User account management
- `chpass.html` — Password change

Shared styles are in `docs/site/dep/style.css`.

## License

See [LICENSE](LICENSE) for license information.

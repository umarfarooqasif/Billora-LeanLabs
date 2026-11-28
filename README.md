# Billora

Billora is a self-hosted billing and collection platform for internet service providers, developed by Muhammad Umar Farooq Asif under Lean Labs.

It brings subscriber records, monthly billing and field collections into a single application. It runs alongside MikroTik and ZalPro rather than replacing them.

## Features

- Customer and connection records, service packages and areas
- Monthly billing, payments, adjustments, refunds and receipt printing
- Customer PDF imports with preview and validation
- Collector assignments and offline payment collection through a Flutter app
- User permissions, audit history and encrypted backups

Thermal printer integration is planned separately. See the [implementation notes](docs/phase6.md) for the current dashboard coverage.

## Installation

On a fresh Ubuntu or Debian VM:

```bash
git clone https://github.com/umarfarooqasif/Billora-LeanLabs.git
cd Billora-LeanLabs
sudo ./install.sh
```

For public HTTPS, use `sudo ./install.sh --domain billing.example.com`. For private-network HTTPS, use `sudo ./install.sh --lan-https 192.168.1.50`.

The installer sets up Docker, generates credentials, starts the services, runs database migrations and schedules encrypted backups. Store a secure copy of `.env` off the server; it contains the backup passphrase and encryption keys.

## Importing customers

The importer expects a supported legacy customer PDF format. Preview the import before committing:

```bash
cp customers.pdf storage/
docker compose exec api python -m app.import_cli /data/storage/customers.pdf
```

Append `--commit` only after reviewing the preview. Read the [first billing run instructions](docs/phase3.md) before generating invoices.

## Maintenance

| Task | Command |
| --- | --- |
| Service status | `docker compose ps` |
| API logs | `docker compose logs -f api` |
| Update | `./scripts/update.sh` |
| Backup | `./scripts/backup.sh` |
| Verify latest backup | `./scripts/restore.sh latest` |

See [deployment notes](docs/deployment.md) before restoring live data.

## Development

The backend uses FastAPI, SQLAlchemy, Alembic and PostgreSQL 16. The dashboard uses Next.js and TypeScript, and the collector app uses Flutter.

```bash
cd backend
python -m venv .venv
source .venv/bin/activate
pip install -r requirements-dev.txt
export DATABASE_URL=postgresql+psycopg://postgres:postgres@localhost:5432/isp_test
python -m pytest
```

Use a dedicated PostgreSQL test database with the privileges required by the test suite, never a production database.

- [Web dashboard](web/README.md)
- [Collector app](mobile/collector_app/README.md)
- [Architecture](docs/architecture.md)

Keep customer exports, backups and credentials out of version control.

[Lean Labs](https://farooqindustries.com/leanlabs)

# Esprit Agri — Smart Agriculture & Farm Management Platform

A full-stack **Symfony 5.4** web application that brings farm operations, marketplace commerce, recruitment, investment, accounting and customer care into one role-based platform for **administrators**, **farmers (agriculteurs)** and **clients**.

Built with Twig templates, Doctrine ORM, form validation, security/2FA, PDF and barcode generation, and integrations for **Google OAuth**, **Google Authenticator**, **Twilio SMS**, **UltraMsg WhatsApp**, **geocoding/localization** and email delivery.

![Symfony](https://img.shields.io/badge/Symfony-5.4-000000?logo=symfony&logoColor=white)
![PHP](https://img.shields.io/badge/PHP-%3E%3D7.2.5-777BB4?logo=php&logoColor=white)
![Doctrine](https://img.shields.io/badge/Doctrine%20ORM-2.16-FC6D26)
![Twig](https://img.shields.io/badge/Views-Twig-3F7E44?logo=twig&logoColor=white)
![PostgreSQL](https://img.shields.io/badge/PostgreSQL-15-4169E1?logo=postgresql&logoColor=white)
![Docker Compose](https://img.shields.io/badge/Docker%20Compose-ready-2496ED?logo=docker&logoColor=white)

---

## Overview

Esprit Agri is organised around three role-specific workspaces behind one Symfony application:

- **Admin** — platform oversight, user and content management, accounting, recruitment, investment and complaints.
- **Agriculteur** — manage crops, livestock, medical treatments, workers, teams, products and job/investment announcements.
- **User / Client** — browse the marketplace, manage a cart, rate products, apply to jobs, follow investments, submit complaints and interact with services.

The codebase contains **25 controllers**, **19 Doctrine entities**, **18 repositories**, **20 form types** and a large set of Twig templates split between front-office and back-office views.

## Functional domains

| Domain | What is implemented | Key entities / controllers |
| --- | --- | --- |
| **Farm operations** | Crops, livestock, medical treatments, veterinarians, workers and teams, with calendar events and location support | `Culture`, `Betail`, `Traitementmedicale`, `Veterinaire`, `Ouvrier`, `Equipe`, `CalendarSubscriber` |
| **Marketplace & sales** | Product catalogue and categories, shopping cart, clients, product notes and star ratings | `Produit`, `Category`, `Cart`, `Client`, `Note`; `ProduitController`, `CartController`, `RatingController` |
| **HR & recruitment** | Job announcements, applications and candidate follow-up, with PDF application documents and SMS notifications | `Annoncerecrutement`, `Candidature`; `AnnoncerecrutementController`, `CandidatureController` |
| **Investment** | Investment announcements and negotiation workflow, with QR-coded documents | `Annonceinvestissement`, `Negociation`; `AnnonceinvestissementController`, `NegociationController` |
| **Accounting** | Balance sheet and income statement management with generated PDF reports | `Bilancomptable`, `Bilanresultat`; `BilancomptableController`, `BilanresultatController` |
| **Customer care** | Complaints, internal messages and multi-channel notifications | `Reclamation`, `MessengerMessages`; `ReclamationController`, `SmsController` |
| **Identity & access** | Registration, email verification, login, Google OAuth, Google Authenticator 2FA, password reset and role-based access control | `User`, `UserAuthenticator`, `GoogleAuthenticator`, `EmailVerifier` |
| **Documents & utilities** | PDF export (Dompdf / mPDF), QR codes, barcodes, charts, calendars, pagination and geocoding | `SendMailService`, `TwilioService`, `CalendarSubscriber`, `LocalizationController` |

## Architecture

```mermaid
flowchart LR
  browser["Browser<br/>Twig templates · Bootstrap theme"] -->|HTTP| symfony["Symfony 5.4<br/>25 controllers · forms · validators"]
  symfony --> security["Security layer<br/>login · Google OAuth · 2FA · email verification"]
  symfony --> doctrine["Doctrine ORM<br/>19 entities · 18 repositories"]
  doctrine --> db[("PostgreSQL 15<br/>or MySQL")]
  symfony --> services["Domain services<br/>SendMailService · TwilioService"]
  services --> sms["Twilio SMS"]
  services --> whatsapp["UltraMsg WhatsApp"]
  services --> mail["Gmail SMTP / SendGrid"]
  symfony --> tools["Documents & UI<br/>PDF · QR · barcode · charts · calendar"]
  symfony --> integrations["External APIs<br/>Google OAuth · geocoding"]
```

### Request & security flow

1. Routes are declared with annotations in controllers and handled by Symfony's front controller in `public/index.php`.
2. `UserAuthenticator` and `GoogleAuthenticator` authenticate users against `App\Entity\User` (looked up by email).
3. `scheb/2fa-bundle` adds a two-factor challenge (Google Authenticator + backup codes), and `EmailVerifier` handles signed email-verification links.
4. Access control maps URL prefixes to roles: `/admin` → `admin`, `/agriculteur` → `agriculteur`, `/user` → any fully authenticated user.
5. Domain services handle side effects: `SendMailService` for transactional email and `TwilioService` for SMS; PDF, QR-code and barcode helpers are used directly in controllers.

## Tech stack

| Layer | Technologies |
| --- | --- |
| **Backend** | PHP (`>=7.2.5`, PHP 8.1+ recommended), Symfony `5.4.*`, Symfony Flex, Doctrine ORM `^2.16`, Doctrine Migrations, Doctrine Messenger |
| **Views & assets** | Twig 2.12+ / 3.x, Twig Intl/Extra, Symfony UX Chart.js, Symfony UX Notify, SB Admin 2 public theme assets, minimal Stimulus bootstrap in `assets/` |
| **Database** | PostgreSQL 15 (Docker Compose) or MySQL — configured through `DATABASE_URL` |
| **Security** | Symfony Security, `knpuniversity/oauth2-client-bundle` + `league/oauth2-google`, `scheb/2fa-bundle` + Google Authenticator + backup codes, `symfonycasts/verify-email-bundle` |
| **Documents & data** | Dompdf, mPDF, Endroid QR Code, Picqer barcode generator, `tattali/calendar-bundle`, KnpPaginator, Stof Doctrine Extensions |
| **Integrations** | Google OAuth, geocoding/localization, Gmail SMTP / Google Mailer / SendGrid Mailer, Twilio SMS, UltraMsg WhatsApp |
| **Tooling** | Composer, Docker Compose (PostgreSQL + Mercure hub + Mailcatcher override), PHPUnit `^9.5`, Symfony Profiler / Maker / PHPUnit Bridge |

## Getting started

### Prerequisites

- **PHP 8.1+** with common extensions (`ctype`, `iconv`, `pdo_pgsql` or `pdo_mysql`, `openssl`, `curl`, `mbstring`, `xml`)
- **Composer 2**
- **Docker** (optional, for the bundled PostgreSQL 15 + Mailcatcher + Mercure services)
- A database: the bundled PostgreSQL 15 container, or a local MySQL/PostgreSQL server

### 1. Install dependencies

```bash
composer install
```

### 2. Configure the environment

Copy or override values in `.env.local` (not committed) rather than editing the committed `.env`:

```dotenv
APP_ENV=dev
APP_SECRET=change-me-to-a-long-random-string

# PostgreSQL from compose.yaml
DATABASE_URL="postgresql://app:!ChangeMe!@127.0.0.1:5432/app?serverVersion=15&charset=utf8"

# Mail, OAuth, SMS and Mercure
MAILER_DSN=null://null
GOOGLE_CLIENT_ID=your-google-client-id
GOOGLE_CLIENT_SECRET=your-google-client-secret
MERCURE_URL=https://example.com/.well-known/mercure
MERCURE_PUBLIC_URL=https://example.com/.well-known/mercure
MERCURE_JWT_SECRET=change-me

# Optional PostgreSQL container overrides
POSTGRES_DB=app
POSTGRES_USER=app
POSTGRES_PASSWORD=!ChangeMe!
```

> The committed `.env` uses development defaults and a MySQL DSN. Replace all credentials with your own before running or deploying, and never commit real secrets.

### 3. Start the database (and optional services)

```bash
# PostgreSQL 15 + Mailcatcher + Mercure from compose.yaml + compose.override.yaml
docker compose up -d

# or start only PostgreSQL
docker compose up -d database
```

### 4. Create the schema

```bash
php bin/console doctrine:database:create
php bin/console doctrine:migrations:migrate --no-interaction
```

Two migrations are included (`Version20231205224907`, `Version20231206040339`).

### 5. Run the app

```bash
# Built-in PHP server
php -S localhost:8000 -t public

# or, with Symfony CLI installed
symfony server:start
```

Open `http://localhost:8000`. Mailcatcher (if started via Compose) is available at `http://localhost:1080`.

### Run tests & checks

```bash
php vendor/bin/phpunit
php bin/console lint:twig templates
php bin/console lint:yaml config
```

PHPUnit is configured through `phpunit.xml.dist`, but only `tests/bootstrap.php` is present — there are no test cases yet.

## Environment variables

| Variable | Purpose |
| --- | --- |
| `APP_ENV`, `APP_SECRET` | Symfony environment and application secret |
| `DATABASE_URL` | Doctrine connection string (MySQL or PostgreSQL) |
| `MESSENGER_TRANSPORT_DSN` | Symfony Messenger transport (Doctrine transport by default) |
| `MAILER_DSN`, `MAILER_URL` | Outgoing email transport (Gmail, SendGrid, SMTP, or `null://null` for dev) |
| `GOOGLE_CLIENT_ID`, `GOOGLE_CLIENT_SECRET` | Google OAuth / Google API credentials |
| `MERCURE_URL`, `MERCURE_PUBLIC_URL`, `MERCURE_JWT_SECRET` | Mercure hub URLs and JWT secret (Compose-ready; configure if enabling realtime) |
| `POSTGRES_DB`, `POSTGRES_USER`, `POSTGRES_PASSWORD`, `POSTGRES_VERSION` | Optional overrides consumed by `compose.yaml` |

Application-level settings also live in `config/packages/`: `security.yaml`, `scheb_2fa.yaml`, `knpu_oauth2_client.yaml`, `doctrine.yaml`, `mailer.yaml`, `messenger.yaml`, `stof_doctrine_extensions.yaml`, and more.

## Project structure

```text
.
├── assets/                    # Symfony UX / Stimulus bootstrap
├── bin/                       # Symfony console
├── config/
│   ├── packages/              # security, 2FA, OAuth, doctrine, mailer, messenger, …
│   └── routes/                # annotations, 2FA, calendar, QR code
├── migrations/                # 2 Doctrine migration versions (Dec 2023)
├── public/                    # front controller + SB Admin 2 theme assets
├── src/
│   ├── Controller/            # 25 controllers across all domains
│   ├── Entity/                # 19 Doctrine entities
│   ├── EventSubscriber/       # CalendarSubscriber
│   ├── Form/                  # 20 form types (CRUD, registration, password reset)
│   ├── Repository/            # 18 repositories
│   ├── Security/              # UserAuthenticator, GoogleAuthenticator, EmailVerifier
│   └── Service/               # SendMailService, TwilioService
├── templates/                 # Twig views grouped by front/back-office domain
├── tests/                     # PHPUnit bootstrap
├── translations/
├── compose.yaml               # PostgreSQL 15 + Mercure recipe
├── compose.override.yaml      # published ports + Mailcatcher
├── composer.json
└── phpunit.xml.dist
```

## Design notes & limitations

- **Learning-project hardening needed.** Before any real deployment, switch the password hasher from `plaintext` to `auto`/bcrypt/argon2, rotate every credential currently present in `.env`, move secrets to `.env.local` or a secret manager, and tighten role/ownership checks.
- **External services need your own accounts.** Google OAuth, Gmail/SendGrid, Twilio, UltraMsg, geocoding and any Mercure usage require valid credentials; with placeholder values those flows will be unavailable while the rest of the app still runs.
- **Assets are theme-based.** The UI ships prebuilt public assets and Twig templates; there is no root Webpack/Encore build pipeline configured.
- **CRM-style breadth over depth.** The platform demonstrates a wide domain model (farm, commerce, HR, investment, accounting) in a single Symfony app; many workflows are CRUD-based and would benefit from service-layer extraction, automated tests and finer-grained authorization.

---

Built with Symfony 5.4 · maintained by [Thamer Souelmi](https://github.com/thamer-souelmi)

# Agillus Health

A comprehensive health management platform that enables users to track their daily lifestyle through structured daily records ("daily sheets"), with integrated professional oversight and AI-powered insights.

## Overview

Agillus Health is a startup-style MVP designed for scalability, modularity, and future expansion into a complete health ecosystem platform. It bridges users with healthcare professionals through a robust role-based system, providing intelligent tracking and recommendations across nutrition, exercise, medication, and hydration.

## Key Features

### 📊 Daily Tracking

- **Water Intake Tracking** — scheduled push notifications for hydration reminders
- **Exercise Tracking** — support for strength training, cardio, pilates, etc., with detailed metrics (sets, reps, weight, duration, distance)
- **Nutrition Tracking** — food logging with estimated weight, calories, macronutrients, and micronutrients
- **Medication Management** — scheduled reminders and adherence tracking

### 👥 Role-Based Professional Integration

- **User Roles:** User, Personal Trainer, Nutritionist, Doctor
- **Cross-Professional Visibility:** Configurable permissions for professionals to monitor user records
- **Privacy Controls:** User-defined data sharing policies

### 🤖 AI-Powered Intelligence

- **Meal Recognition** — AI-assisted meal identification via image input
- **Nutritional Estimation** — automated macronutrient and micronutrient calculation
- **Meal Planning** — AI-generated meal plans (daily, weekly, monthly)
- **Workout Planning** — AI-assisted exercise suggestions and routines
- **Health Insights** — recommendations for professionals (e.g., supplementation suggestions)

## Tech Stack

| Layer | Technology |
| --- | --- |
| **Backend** | Laravel 13 |
| **Frontend** | Vue.js 3 with Inertia.js |
| **Mobile** | Progressive Web App (PWA) |
| **Database** | MySQL (abstracted for engine flexibility) |

## Prerequisites

- **PHP:** 8.3 or higher
- **Node.js:** 20.x or higher
- **MySQL:** 8.0 or higher
- **Composer:** latest version
- **npm or yarn:** latest version

## Installation

### 1. Clone the Repository

```bash
git clone https://github.com/agillus/agillus-health.git
cd agillus-health
```

### 2. Install Backend Dependencies

```bash
composer install
```

### 3. Configure Environment

```bash
cp .env.example .env
php artisan key:generate
```

Update `.env` with your local database and service credentials:

```env
DB_CONNECTION=mysql
DB_HOST=127.0.0.1
DB_PORT=3306
DB_DATABASE=agillus_health
DB_USERNAME=root
DB_PASSWORD=
```

### 4. Install Frontend Dependencies

```bash
npm install
```

### 5. Run Database Migrations

```bash
php artisan migrate
```

### 6. (Optional) Seed Sample Data

```bash
php artisan db:seed
```

## Running Locally

### Development Mode

Start both the Laravel and Vue.js development servers in separate terminals:

**Terminal 1 — Laravel Backend:**

```bash
php artisan serve
```

The backend will be available at `http://localhost:8000`

**Terminal 2 — Frontend Hot Reload:**

```bash
npm run dev
```

Vite will watch for changes and hot-reload your Vue.js components.

### Production Build

```bash
npm run build
```

This generates optimized assets for production deployment.

## Testing

### Unit and Feature Tests (PHPUnit)

```bash
php artisan test
```

### Run Specific Test Suite

```bash
php artisan test --filter=FeatureName
```

### Coverage Report

```bash
php artisan test --coverage
```

## Project Structure

```text
agillus-health/
├── app/                    # Laravel application code
│   ├── Models/            # Eloquent models
│   ├── Http/              # Controllers, Requests, Resources
│   ├── Services/          # Business logic and AI integrations
│   └── ...
├── database/              # Migrations, seeders, factories
├── resources/
│   ├── js/                # Vue.js components and pages
│   ├── css/               # Stylesheets
│   └── views/             # Inertia.js page templates
├── routes/                # API and web routes
├── config/                # Laravel configuration files
├── public/                # Publicly accessible assets
├── storage/               # File uploads and cache
├── tests/                 # PHPUnit tests
├── .env.example           # Environment template
├── composer.json          # PHP dependencies
├── package.json           # Node.js dependencies
└── vite.config.js         # Vite configuration
```

## Environment Variables

Key configuration values in `.env`:

```env
# App
APP_NAME=AggillusHealth
APP_ENV=local
APP_DEBUG=true
APP_URL=http://localhost:8000

# Database
DB_CONNECTION=mysql
DB_HOST=127.0.0.1
DB_PORT=3306
DB_DATABASE=agillus_health
DB_USERNAME=root
DB_PASSWORD=

# Mail (for notifications)
MAIL_MAILER=smtp
MAIL_HOST=smtp.mailtrap.io
MAIL_PORT=2525

# AI Services (meal recognition, meal planning, etc.)
AI_SERVICE_KEY=your_ai_service_key
```

## Internationalization (i18n)

Agillus Health supports:

- **Chat/Code Language:** Portuguese (pt-BR)
- **Documentation/Code Writing:** English
- **User Interface:** Portuguese (pt-BR) with i18n framework support

See `resources/lang/` for translation files and `config/app.php` for language configuration.

## Architecture Highlights

### Scalability

- **Service Layer Pattern** — Business logic separated from HTTP concerns
- **Repository Pattern** — Data access abstraction for flexible storage
- **Queue Jobs** — Async processing for AI calls, notifications, and batch operations
- **Database Abstraction** — MySQL abstraction layer supports future engine changes

### Modularity

- **Feature-Based Folder Structure** — Organized by domain (nutrition, exercise, medications, etc.)
- **API-First Design** — Backend exposes RESTful APIs for flexible frontend integration
- **PWA Approach** — Single codebase for web and mobile without native overhead

### Security

- **Role-Based Access Control (RBAC)** — User, Personal Trainer, Nutritionist, Doctor roles
- **Privacy by Design** — User-defined data sharing permissions
- **Encrypted Data Storage** — Sensitive health information protection
- See [SECURITY.md](.github/SECURITY.md) for vulnerability reporting

## Contributing

We welcome contributions! Please see [CONTRIBUTING.md](.github/CONTRIBUTING.md) for guidelines on:

- Branch strategy (`main` for production, `develop` for development)
- Pull request process and code review expectations
- Coding standards and commit message conventions
- Setting up a development environment

### Quick Start for Contributors

```bash
# Create feature branch from develop
git checkout develop
git checkout -b feature/your-feature-name

# Make changes, commit, and push
git push origin feature/your-feature-name

# Open a Pull Request against develop
```

## Code of Conduct

We are committed to providing a welcoming and inclusive environment. Please review our [CODE_OF_CONDUCT.md](.github/CODE_OF_CONDUCT.md).

## Support

For questions, issues, or feature requests:

- 📋 **GitHub Issues:** [Open an issue](https://github.com/agillus/agillus-health/issues)
- 📧 **Email:** See [SUPPORT.md](.github/SUPPORT.md) for contact information
- 🔒 **Security Issues:** See [SECURITY.md](.github/SECURITY.md) for responsible disclosure

## License

This project is licensed under the [MIT License](LICENSE). See the LICENSE file for details.

---

**Last Updated:** 2026-04-29

Built with ❤️ by the Agillus Team

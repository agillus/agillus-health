# Contributing to Agillus Health

Thank you for your interest in contributing to Agillus Health! We welcome contributions from developers, designers, and community members. This guide outlines the process and expectations for contributing to the project.

## Code of Conduct

We are committed to providing a welcoming and inclusive environment. All contributors are expected to adhere to our [Code of Conduct](CODE_OF_CONDUCT.md).

## Ways to Contribute

### 🐛 Report Bugs

Found a bug? Please open a GitHub issue with:

- A clear, descriptive title
- Steps to reproduce the issue
- Expected vs. actual behavior
- Environment details (OS, PHP version, Node.js version, browser)
- Screenshots or logs if applicable

**Security issues:** Do NOT open a public issue. See [Security Reporting](#security-reporting) instead.

### ✨ Request Features

Have an idea? Open a GitHub issue with:

- A clear description of the feature
- Use cases and why it matters
- Proposed implementation (if you have one)

### 📚 Improve Documentation

- Fix typos, clarify instructions, or add examples
- Update architecture diagrams or API documentation
- Translate docs (when supported)

### 💻 Contribute Code

Pick an issue, create a feature branch, and open a pull request (see [Development Workflow](#development-workflow) below).

## Prerequisites

Before setting up your development environment, ensure you have:

- **Git** — version 2.30+
- **PHP** — 8.3 or higher
- **Node.js** — 20.x or higher
- **Composer** — latest version
- **MySQL** — 8.0 or higher
- **npm or yarn** — latest version

## Local Development Setup

### 1. Fork the Repository

```bash
# Click "Fork" on GitHub, then:
git clone https://github.com/your-username/agillus-health.git
cd agillus-health
```

### 2. Add Upstream Remote

```bash
git remote add upstream https://github.com/agillus/agillus-health.git
git fetch upstream
```

### 3. Install Dependencies

```bash
# Backend
composer install

# Frontend
npm install
```

### 4. Configure Environment

```bash
cp .env.example .env
php artisan key:generate
```

Update `.env` with your local database credentials:

```env
DB_CONNECTION=mysql
DB_HOST=127.0.0.1
DB_PORT=3306
DB_DATABASE=agillus_health_dev
DB_USERNAME=root
DB_PASSWORD=
```

### 5. Initialize Database

```bash
php artisan migrate
php artisan db:seed  # Optional: load sample data
```

### 6. Start Development Servers

**Terminal 1:**

```bash
php artisan serve
```

**Terminal 2:**

```bash
npm run dev
```

Visit `http://localhost:8000` in your browser.

## Development Workflow

### Branch Strategy

We follow a **GitFlow-inspired** branching model:

| Branch | Purpose | Source | Target |
| --- | --- | --- | --- |
| `main` | Production release | N/A | N/A |
| `develop` | Integration branch | N/A | N/A |
| `feature/*` | New feature | `develop` | `develop` |
| `bugfix/*` | Bug fix | `develop` | `develop` |
| `hotfix/*` | Emergency fix | `main` | `main` + `develop` |

### Creating a Feature Branch

```bash
# Sync with upstream
git fetch upstream
git checkout develop
git reset --hard upstream/develop

# Create feature branch
git checkout -b feature/your-feature-name
```

**Branch naming conventions:**

- `feature/water-intake-tracking`
- `bugfix/notification-timing`
- `hotfix/authentication-bypass`

### Commit Messages

We use **Conventional Commits** format:

```text
<type>(<scope>): <subject>

<body>

<footer>
```

#### Type

- `feat` — new feature
- `fix` — bug fix
- `refactor` — code restructuring (no behavior change)
- `docs` — documentation only
- `style` — formatting, linting (no logic change)
- `test` — adding or updating tests
- `chore` — dependency updates, tooling

#### Scope (optional)

- `backend`, `frontend`, `auth`, `nutrition`, `notifications`, etc.

#### Examples

```bash
git commit -m "feat(nutrition): add meal image recognition"
git commit -m "fix(auth): prevent double login on slow networks"
git commit -m "docs(readme): clarify installation steps"
git commit -m "test(exercise): add unit tests for set/rep validation"
git commit -m "refactor(database): optimize user query performance"
```

### Pushing and Creating a Pull Request

```bash
git push origin feature/your-feature-name
```

Then open a **Pull Request (PR)** on GitHub against the `develop` branch.

## Pull Request Process

### PR Requirements

Before submitting a PR, ensure:

1. ✅ **Tests pass:** `php artisan test`
2. ✅ **Code is linted:** `npm run lint` (ESLint + PHP CodeSniffer)
3. ✅ **No console errors or warnings**
4. ✅ **Branch is up-to-date with `develop`:**

   ```bash
   git fetch upstream
   git rebase upstream/develop
   git push --force-with-lease origin feature/your-feature-name
   ```

5. ✅ **Commit messages follow Conventional Commits**

### PR Template

When opening a PR, fill out the PR template with:

- **Description** — what does this PR do?
- **Related issue** — closes #123 (if applicable)
- **Type of change** — feature / bug fix / refactor / documentation
- **Testing** — how was this tested?
- **Screenshots/videos** — if UI changes
- **Breaking changes** — any backwards-incompatible changes?

### Code Review

- At least **1 maintainer review** is required before merge
- Maintainers may request changes, clarifications, or improvements
- Please respond to feedback promptly; stale PRs may be closed
- Once approved, a maintainer will merge your PR

## Code Standards

### PHP (Backend)

We follow **PSR-12** (PHP Standard Recommendations):

```bash
# Check compliance
./vendor/bin/phpcs --standard=PSR12 app/

# Auto-fix issues
./vendor/bin/phpcbf --standard=PSR12 app/
```

Key points:

- 4-space indentation
- Classes use PascalCase (`UserController`)
- Methods use camelCase (`getUserData()`)
- Constants use UPPER_SNAKE_CASE (`DB_TIMEOUT`)
- Type hints for all parameters and return types

```php
// ✅ Good
public function getUserMedications(User $user): Collection
{
    return $user->medications()
        ->where('is_active', true)
        ->get();
}

// ❌ Bad
public function get_user_meds($user)
{
    return $user->medications()->get();
}
```

### JavaScript / Vue.js (Frontend)

We use **ESLint** + **Prettier**:

```bash
# Check linting
npm run lint

# Auto-format
npm run format
```

Key points:

- 2-space indentation
- Use `const` and `let` (no `var`)
- Semicolons required
- Single quotes for strings
- Component names in PascalCase (`UserProfile.vue`)
- Props and data keys in camelCase

```vue
<!-- ✅ Good -->
<template>
  <div class="user-card">
    <h2>{{ user.fullName }}</h2>
    <button @click="handleEdit">Edit</button>
  </div>
</template>

<script>
export default {
  props: {
    userId: {
      type: Number,
      required: true,
    },
  },
  data() {
    return {
      user: null,
    };
  },
};
</script>
```

### Database Migrations

- Use descriptive names: `create_user_medications_table`
- Include rollback logic in `down()`
- Use appropriate field types and constraints

```php
Schema::create('user_medications', function (Blueprint $table) {
    $table->id();
    $table->foreignId('user_id')->constrained()->onDelete('cascade');
    $table->string('name');
    $table->text('description')->nullable();
    $table->timestamps();
});
```

## Testing

### Running Tests

```bash
# All tests
php artisan test

# Specific test class
php artisan test tests/Unit/MedicationTest.php

# With coverage
php artisan test --coverage
```

### Writing Tests

- Test files go in `tests/Unit/` or `tests/Feature/`
- Use descriptive test names: `test_user_can_log_exercise()`
- Test one behavior per test
- Follow AAA pattern (Arrange, Act, Assert)

```php
// ✅ Good
public function test_user_can_log_exercise_with_valid_data()
{
    $user = User::factory()->create();

    $response = $this->actingAs($user)
        ->post('/api/exercises', [
            'type' => 'cardio',
            'duration' => 30,
        ]);

    $response->assertStatus(201);
    $this->assertDatabaseHas('exercises', [
        'user_id' => $user->id,
        'type' => 'cardio',
    ]);
}
```

### Coverage Expectations

- Aim for **70%+ code coverage** in critical paths (auth, nutrition, medications)
- All public methods should have tests

## Documentation

### Code Comments

- Comment **why**, not **what** (code shows the "what")
- Use inline comments sparingly
- Use docblocks for classes and public methods

```php
// ✅ Good docblock
/**
 * Calculate daily macronutrient totals for a user.
 *
 * Sums all logged meals for the given date and returns
 * aggregated macros (protein, carbs, fats).
 *
 * @param User $user
 * @param Carbon $date
 * @return array{protein: float, carbs: float, fats: float}
 */
public function calculateDailyMacros(User $user, Carbon $date): array
{
    // Implementation
}
```

### Architecture Documentation

- Major architectural decisions should be documented in `docs/architecture/`
- Include diagrams for complex workflows (Mermaid, PlantUML)
- Update docs when changing core systems

## Performance and Security

### Performance

- Use database **eager loading** (`.with()`) to prevent N+1 queries
- Cache expensive computations
- Index frequently-queried columns
- Monitor query performance in tests

### Security

- **Never** commit secrets (API keys, tokens, passwords)
- Use `.env` for sensitive configuration
- Validate and sanitize all user inputs
- Use Laravel's built-in protections (CSRF, SQL injection prevention)
- For security vulnerabilities, see [Security Reporting](#security-reporting)

## Security Reporting

**Do NOT** open a public GitHub issue for security vulnerabilities.

Instead, report privately via email to `security@agillus.health` (or see [SECURITY.md](SECURITY.md) for more details).

Include:

- Description of the vulnerability
- Steps to reproduce
- Potential impact
- Suggested fix (if you have one)

---

## Getting Help

- **Questions?** Open a [GitHub Discussion](https://github.com/agillus/agillus-health/discussions)
- **Documentation:** Check [README.md](../README.md)
- **Architecture:** See `docs/architecture/`
- **Support:** See [SUPPORT.md](SUPPORT.md)

---

## Recognition

All contributors will be recognized in:

- GitHub Contributors page
- Release notes (for significant contributions)
- `docs/contributors.md` (coming soon)

---

Thank you for contributing to Agillus Health! 🎉

**Last Updated:** 2026-04-29

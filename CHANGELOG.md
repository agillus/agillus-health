# Changelog

All notable changes to Agillus Health will be documented in this file.

The format is based on [Keep a Changelog](https://keepachangelog.com/en/1.0.0/),
and this project adheres to [Semantic Versioning](https://semver.org/spec/v2.0.0.html).

## [Unreleased]

### Planned

- Advanced analytics dashboard for health professionals
- Integration with wearable devices (fitness trackers, smartwatches)
- Multi-language support expansion (Spanish, French, German)
- Mobile native apps (iOS, Android)
- Prescription management integration
- Video consultation features for professionals
- Advanced AI meal planning with dietary restrictions
- Integration with popular fitness apps (Strava, MyFitnessPal)
- Offline-first capabilities for PWA

---

## [0.1.0] - 2026-04-29

### Added

#### Core Features

- **Daily Sheets System** — Structured daily lifestyle tracking interface
- **Water Intake Tracking** — Log water consumption with daily intake monitoring
- **Push Notifications** — Scheduled hydration reminders and habit alerts
- **Exercise Tracking** — Log various exercise types (strength training, cardio, pilates, cycling, running, etc.) with detailed metrics:
  - Sets, reps, and weight for strength training
  - Duration and distance for cardio
  - Form notes and difficulty ratings
- **Nutrition Tracking** — Food logging with:
  - Estimated weight and portion sizes
  - Calorie counting
  - Macronutrient tracking (protein, carbs, fats)
  - Micronutrient tracking (vitamins, minerals)
- **Medication Management** — Track medications with:
  - Scheduled reminders
  - Adherence tracking
  - Dosage and frequency management
  - Side effect notes

#### Role-Based Professional Integration

- **Multi-role System** — Support for User, Personal Trainer, Nutritionist, and Doctor roles
- **User-Professional Linking** — Users can connect with one or more healthcare professionals
- **Privacy Controls** — User-defined data sharing permissions between professionals
- **Cross-Professional Visibility** — Configurable visibility rules allowing professionals to monitor relevant records based on permissions
- **Professional Notes** — Ability for professionals to add notes and recommendations

#### AI-Powered Features

- **AI Meal Recognition** — Image-based meal identification and logging
- **Automated Nutritional Estimation** — AI-powered calculation of macronutrients and micronutrients from meal data
- **AI Meal Planning** — Daily, weekly, and monthly meal plan generation based on user goals and preferences
- **AI Workout Suggestions** — Intelligent exercise recommendations based on user history and goals
- **Health Insights for Professionals** — AI-generated insights and recommendations (supplementation suggestions, patterns, alerts)

#### Platform & Technology

- **Backend** — Laravel 13 REST API with role-based access control
- **Frontend** — Vue.js 3 with Inertia.js server-side rendering
- **Mobile** — Progressive Web App (PWA) with offline capabilities and installability
- **Database** — MySQL with abstraction layer for future engine flexibility
- **Internationalization** — Full i18n support for Portuguese (pt-BR) UI and English documentation/code

#### Community & Documentation

- **README.md** — Comprehensive project overview, setup instructions, and feature documentation
- **CONTRIBUTING.md** — Contribution guidelines with Git workflow, code standards, and testing expectations
- **CODE_OF_CONDUCT.md** — Community standards with inclusive, health-respecting behavior expectations
- **SECURITY.md** — Vulnerability reporting procedures and security best practices
- **SUPPORT.md** — User support channels and troubleshooting guidance
- **GOVERNANCE.md** — Project governance model and decision-making process
- **GitHub Actions** — Automated testing pipeline for CI/CD

### Changed

- Initial release; no prior versions to compare against

### Known Limitations

- **MVP Stage:** Feature set is intentionally focused on core functionality
- **AI Features:** Alpha stage; accuracy and recommendations will improve with data
- **Scalability:** Current infrastructure supports small to medium user bases; enterprise scaling planned for 1.0
- **Platform Support:** PWA tested on modern browsers; older browser compatibility limited
- **Data Storage:** Single-region MySQL; multi-region replication planned
- **Professional Workflows:** Basic integration; advanced features like video consultation planned for 2.0

### Security & Privacy

- User health data encrypted at rest and in transit
- Role-based access control prevents unauthorized data access
- No third-party data sharing without explicit user consent
- GDPR-compliant data handling (EU users)
- Privacy controls allow users to manage professional access

### Testing & Quality

- PHPUnit test suite for backend with focus on access control and data integrity
- Feature tests for critical workflows (authentication, data access, professional integration)
- Linting with PSR-12 (PHP) and ESLint (JavaScript)
- Manual testing on modern browsers and PWA environments

---

## Versioning & Release Notes

### Semantic Versioning

We follow [Semantic Versioning](https://semver.org/):

- **0.x.y** — Pre-release phase (breaking changes possible without major version bump)
- **1.0.0+** — Stable release (breaking changes require major version bump)

### Release Cadence

- **0.1.x → 0.2.0** — Bi-weekly releases with new features and bug fixes
- **Patch releases (0.1.1, 0.1.2, etc.)** — As-needed for critical bug fixes and security patches
- **Stable release (1.0.0)** — Planned when core features are production-ready and stable

### How to Track Changes

- **GitHub Releases** — See detailed release notes and download links at [Releases](https://github.com/agillus/agillus-health/releases)
- **Git Tags** — Each release is tagged (v0.1.0, v0.2.0, etc.)
- **This CHANGELOG** — Complete history of all changes and versions

---

## Contributing to the Changelog

When you submit a Pull Request, please:

1. **Reference issues** — Link to the GitHub issue(s) your PR addresses
2. **Describe changes** — Explain what was added, changed, fixed, etc.
3. **Note breaking changes** — Clearly mark any breaking changes
4. **Update CHANGELOG** — Add a line to the appropriate section in `[Unreleased]`

The Owner will review and finalize the CHANGELOG before each release.

See [CONTRIBUTING.md](.github/CONTRIBUTING.md) for more details.

---

## Roadmap

### v0.2.0 (Planned)

- Enhanced professional dashboard with analytics
- Batch export of user data (CSV, PDF)
- Advanced filtering and search for daily records
- Improved AI accuracy with more training data
- Performance optimizations for large datasets

### v0.3.0 (Planned)

- Integration with popular health APIs
- Wearable device synchronization (beta)
- Social features (share progress with friends/family)
- Advanced meal planning with dietary restrictions
- Video consultation support for professionals

### v1.0.0 (Target)

- Production-ready scalability
- Enterprise-grade security and compliance (HIPAA, SOC 2)
- Native mobile apps (iOS, Android)
- Multi-language support expansion
- Advanced analytics and reporting

---

## Support & Questions

For questions about releases, changelog, or versioning:

- See [SUPPORT.md](.github/SUPPORT.md)
- Open a [GitHub Discussion](https://github.com/agillus/agillus-health/discussions)
- Email: `weslley.capelari@gmail.com`

---

## License

Agillus Health is licensed under the [MIT License](LICENSE).

---

**Last Updated:** 2026-04-29

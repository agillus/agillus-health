# Support

Thank you for using Agillus Health! If you need help, we're here to support you.

## ⚠️ Important Disclaimer

**Agillus Health is not a medical device and does not provide medical advice.** The platform is designed for **personal lifestyle tracking only**.

- It is **not** a substitute for professional medical guidance
- Do **not** use it as a diagnosis tool
- Always consult qualified healthcare professionals for medical decisions
- If you experience a medical emergency, seek immediate professional help

Users should always work with qualified professionals (doctors, nutritionists, trainers) when making health decisions.

---

## Support Channels

### 🐛 **Bug Reports & Feature Requests**

**Use GitHub Issues:**

If you encounter a bug or want to suggest a feature, open an issue:

1. Go to [GitHub Issues](https://github.com/agillus/agillus-health/issues)
2. Click **"New Issue"**
3. Choose **"Bug Report"** or **"Feature Request"** template
4. Provide details:
   - **Bug:** what went wrong? steps to reproduce? expected behavior?
   - **Feature:** what would be helpful? why? examples?

**Include:**

- Environment (OS, browser, device type)
- Steps to reproduce (for bugs)
- Screenshots or logs (if applicable)
- Your contact info (optional)

### 💬 **Questions & Discussions**

**Use GitHub Discussions:**

For general questions, ideas, or discussions about Agillus Health:

1. Go to [GitHub Discussions](https://github.com/agillus/agillus-health/discussions)
2. Choose the appropriate category:
   - **Q&A** — how-to questions, troubleshooting
   - **Ideas** — feature ideas and brainstorming
   - **General** — general conversation about the project
3. Post your question with context

**Examples:**

- "How do I export my daily records?"
- "Is there a way to share data with multiple professionals?"
- "Can I use Agillus Health offline?"

### 📧 **Email Support**

For issues not suited to GitHub or if you prefer private communication:

📧 **Email:** `weslley.capelari@gmail.com`

**Subject line:** `[Support] Your topic here`

**Include:**

- Detailed description of your issue
- Steps to reproduce (if applicable)
- Environment details
- Screenshots (if helpful)

**Response time:** We aim to respond within a few days, but response times depend on complexity and current workload.

---

## What Kind of Support Do We Provide?

### ✅ We Can Help With

- **Bug fixes** — something isn't working as intended
- **Technical questions** — how to use features, API documentation
- **Feature suggestions** — ideas for improvements
- **Deployment help** — guidance on running the application locally or on a server
- **Contribution guidance** — help for people wanting to contribute code

### ❌ We Cannot Help With

- **Medical advice** — please consult a healthcare professional
- **Personalized nutrition/training plans** — work with a certified professional
- **Health emergencies** — seek immediate professional medical care
- **Individual customization** — the project is not a custom development service
- **Deployment support for modified versions** — support is for the official repository
- **Third-party integrations** — contact the third-party vendor for support
- **Data recovery** — backup your data regularly

---

## Response Time Expectations

We operate on a **best-effort basis**:

- **GitHub Issues/Discussions:** we check regularly but may not respond immediately
- **Email:** response within a few days
- **Urgent issues:** if critical, mark as `urgent` and provide context
- **Community help:** community members may also answer your questions

**Note:** This is an open source project maintained by volunteers. Response times may vary.

---

## Reporting Security Issues

🔒 **Security concerns should NOT be reported here.**

Please see [SECURITY.md](SECURITY.md) for how to report vulnerabilities privately and responsibly.

---

## Getting the Most Out of Support

### Before Asking

1. **Check the README** — [README.md](../README.md) has installation and usage instructions
2. **Check existing issues** — search [GitHub Issues](https://github.com/agillus/agillus-health/issues) to see if your issue was already reported
3. **Check discussions** — search [GitHub Discussions](https://github.com/agillus/agillus-health/discussions) for similar questions
4. **Check documentation** — look in the `docs/` folder for architecture, API docs, etc.

### When Asking

- **Be specific** — provide exact error messages, steps to reproduce, and context
- **Provide environment info** — OS, browser, PHP/Node version, etc.
- **Share relevant logs** — screenshot, terminal output, browser console errors
- **Be respectful** — remember we're volunteers and appreciate your patience
- **One issue per report** — keep discussions focused

---

## Contributing to Support

### Help Wanted

We welcome community members to help answer questions and support each other:

- Answer questions in [GitHub Discussions](https://github.com/agillus/agillus-health/discussions)
- Comment on issues with helpful information or workarounds
- Improve documentation by submitting pull requests
- Share your experience using Agillus Health

See [CONTRIBUTING.md](CONTRIBUTING.md) for guidelines.

---

## Common Issues

### Installation

**Issue:** `composer install` fails

**Solution:**

- Ensure PHP 8.3+ is installed: `php --version`
- Ensure Composer is installed: `composer --version`
- Try clearing Composer cache: `composer clear-cache`
- Check for conflicting dependencies: `composer diagnose`

**Issue:** `npm install` fails

**Solution:**

- Ensure Node.js 20+ is installed: `node --version`
- Ensure npm is up-to-date: `npm install -g npm@latest`
- Try deleting `node_modules` and `package-lock.json`, then `npm install` again
- Check for disk space: you need ~500MB for dependencies

### Running the Application

**Issue:** Port 8000 is already in use

**Solution:**

```bash
# Use a different port
php artisan serve --port=8001
```

**Issue:** Database connection error

**Solution:**

- Verify MySQL is running
- Check `.env` database credentials
- Ensure the database exists: `php artisan migrate`

### Testing

**Issue:** Tests fail with permission errors

**Solution:**

- Ensure the database user has full permissions
- Ensure `storage/` and `bootstrap/cache/` are writable
- Clear cache: `php artisan cache:clear`

---

## Feedback & Suggestions

We'd love to hear your feedback!

- **Feature ideas?** Open a [Discussion](https://github.com/agillus/agillus-health/discussions) in "Ideas"
- **UX suggestions?** Open an [Issue](https://github.com/agillus/agillus-health/issues) with details
- **Documentation improvements?** Submit a [Pull Request](CONTRIBUTING.md)

---

## Community Guidelines

All interactions in Agillus Health spaces should follow our [Code of Conduct](CODE_OF_CONDUCT.md).

- Be respectful and inclusive
- No harassment, discrimination, or abusive language
- Respect others' privacy and health information
- Help create a welcoming environment for everyone

---

## Useful Resources

- **Repository:** [github.com/agillus/agillus-health](https://github.com/agillus/agillus-health)
- **README:** [README.md](../README.md) — overview, setup, architecture
- **Contributing:** [CONTRIBUTING.md](CONTRIBUTING.md) — how to contribute code
- **Code of Conduct:** [CODE_OF_CONDUCT.md](CODE_OF_CONDUCT.md) — community standards
- **Security:** [SECURITY.md](SECURITY.md) — vulnerability reporting

---

**Last Updated:** 2026-04-29

Thank you for being part of the Agillus Health community! 💙

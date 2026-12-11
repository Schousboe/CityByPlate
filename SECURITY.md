# Security Policy

## Description

CityByPlate is a free, open-source German license plate lookup service that provides information about German registration plate prefixes and their corresponding cities.

This policy explains how security issues can be reported and what contributors should consider when making changes to the project.

## Reporting Security Issues

If you discover a security vulnerability in CityByPlate, please report it responsibly.

**Preferred reporting method:**

- Submit a private report through [GitHub Security Advisories](https://github.com/Schousboe/CityByPlate/security/advisories/new).
- Do not disclose vulnerabilities publicly before they have been reviewed.
- Include enough information to reproduce and understand the issue.

When reporting a vulnerability, include:

- A description of the issue.
- Steps to reproduce it.
- The potential impact.
- Relevant screenshots, logs or proof of concept, if applicable.
- A suggested fix, if you have one.

Reports will be reviewed as soon as possible. There is currently no guaranteed response or resolution time.

## Security Requirements

Contributors should follow these practices:

- Keep dependencies updated and remove unused packages.
- Validate and sanitize user input.
- Avoid inserting untrusted content directly into the DOM.
- Prevent cross-site scripting (XSS) by using safe DOM methods.
- Never commit API keys, passwords or other secrets.
- Follow secure configuration practices when modifying Cloudflare Pages Functions.
- Review third-party scripts and dependencies before adding them.
- Check changes for potential security issues before merging.

## Vulnerability Handling Process

When a vulnerability is reported:

1. **Review:** The report is reviewed to determine whether the issue can be reproduced.
2. **Assessment:** The severity and potential impact are evaluated.
3. **Fix:** A fix or workaround is developed and tested.
4. **Release:** An update is released when the fix is ready.
5. **Disclosure:** Details may be shared publicly after the issue has been resolved.

Critical vulnerabilities will be prioritized over less serious issues.

## Supported Versions

CityByPlate is continuously updated rather than maintained through multiple release branches.

| Version | Security Support |
|---|---|
| Latest release | Supported |
| Older releases | Not guaranteed |
| Development versions | Not guaranteed |

Users should always use the latest available version.

## Hardening Recommendations

For contributors and anyone running a local instance of CityByPlate:

- Use HTTPS when hosting the application.
- Keep Cloudflare Pages configuration up to date.
- Configure appropriate HTTP security headers, including Content-Security-Policy, X-Content-Type-Options and Referrer-Policy.
- Never commit private keys, credentials or other sensitive information.
- Protect access to Cloudflare account credentials and configuration.
- Avoid using `innerHTML` with untrusted input.
- Review third-party scripts before adding them to the project.

## Help

If you encounter unexpected behavior that could indicate a security issue:

- Check the browser console for errors.
- Inspect network requests for unexpected responses or data exposure.
- Check Cloudflare Pages Function logs when investigating backend issues.
- Check the repository for accidentally committed secrets.
- Make sure you are using the latest version.

For general bugs and feature requests, use [GitHub Issues](https://github.com/Schousboe/CityByPlate/issues).

## Authors

**CityByPlate**

- GitHub: [@Schousboe](https://github.com/Schousboe)
- Repository: [github.com/Schousboe/CityByPlate](https://github.com/Schousboe/CityByPlate)

Security reports should preferably be submitted through GitHub Security Advisories.

## Acknowledgments

CityByPlate appreciates everyone who responsibly reports security issues and helps improve the project.

Security recommendations are informed by:

- [OWASP](https://owasp.org/)
- [OWASP Top 10](https://owasp.org/www-project-top-ten/)
- [GitHub Security Advisories](https://docs.github.com/en/code-security/security-advisories)
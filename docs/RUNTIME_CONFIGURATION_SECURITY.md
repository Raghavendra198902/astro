# Runtime configuration security

The former backend/.env.oauth and backend/.env.test tracked runtime files contained sample-looking settings. They are now replaced by sanitized examples. No provider credentials were confirmed active, and no provider-side rotation was performed. Historical copies remain in Git.

- Copy backend/.env.oauth.example or backend/.env.test.example into ignored local runtime files only when needed. Replace every REPLACE_WITH_LOCAL_CONFIGURATION value with a locally provisioned test setting; do not commit the filled copy.
- Do not use example authentication, payment, AI, database or SMTP values in production. Supply secrets through the hosting environment.
- Keep OAuth, paid AI and payment integrations disabled until separately authorized and validated.
- Review historical exposure, provider logs and any actual credentials if these files have ever been customized.
- This security-only commit skips automatic deployment. Run isolated tests and verify privacy, authentication, payment mocks and backend configuration before release.

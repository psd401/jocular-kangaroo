# Files

- [Logging and Error Handling](logging-and-error-handling.md) - How the app logs (Winston-based @/lib/logger with request context and redaction), converts errors into ActionState, enforces logging standards with a custom ESLint plugin, contains React render errors, and rate-limits API handlers.
- [Server Actions and ActionState](server-actions-and-action-state.md) - The server action convention in this Next.js app. It covers the ActionState<T> result union, the documented request-ID/timer/logger template, how error helpers and auth checks fit in, and where actions live. It also records how far the existing actions in /actions/db follow the template.
- [Settings and Configuration](settings-and-configuration.md) - How runtime configuration works. It covers DB-backed settings with a 5-minute cache and environment-variable fallback, the env validation helpers, the environment variables the deployment needs, and the admin APIs for managing, importing and testing settings.

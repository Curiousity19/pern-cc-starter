# Pool

Without a pool,the application typically opens a new database connection per request and closes it once the request finishes (to prevent memory or connection leaks). Opening and closing connections repeatedly also consumes significant resources and slows down the system. A connection pool solves this by maintaining reusable connections, limiting the maximum number of active connections, and closing unused ones after an idle timeout.

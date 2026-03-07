# Solutions

## Task 1: Health Check

### What I found:

The health check endpoint was designed to verify whether the application and its dependencies were running correctly. The service depends on Redis for storing and retrieving shortened URLs.

During testing, the health check needed to confirm:
- The API server is running.
- The Redis service is reachable.
- The application can successfully communicate with Redis.

Without this validation, the system could appear healthy even when Redis is unavailable.

### What I did:

I implemented a health check endpoint that performs the following checks:

1. Verifies the API server is running.
2. Attempts to connect to Redis.
3. Confirms Redis is reachable and responding.

If Redis is reachable, the endpoint returns a healthy response. If Redis is unreachable, the endpoint reports a failure.

### Why:

Health checks are critical in production systems because they allow monitoring systems and orchestration tools to determine whether a service is healthy.

By verifying Redis connectivity, the health check ensures the application can correctly perform its core functionality. This also helps detect infrastructure issues early and prevents traffic from being routed to an unhealthy service.
---

## Task 2: Fix Staging Environment

### What I found:

The staging environment was failing due to two issues:

1. The same health check issue from Task 1 — the container did not include `curl`, which caused the health check to fail.
2. The `.env.staging` configuration used `REDIS_HOST=redis-staging`, but the `docker-compose.yml` file only defined a Redis service named `redis`. Because of this mismatch, the application could not connect to Redis.

### What I did:

1. Updated `.env.staging` to use `REDIS_HOST=redis`, matching the Redis service defined in `docker-compose.yml`.
2. Added `curl` to the Dockerfile so the container could execute the health check successfully.
3. Restarted the containers and verified that both the development and staging environments were correctly connecting to the Redis service.

### Why:

Docker Compose services communicate using the service names defined in the `docker-compose.yml` file. Since the staging environment was configured to connect to `redis-staging`, which did not exist, the application could not establish a connection.

By updating the environment configuration to use the correct service name (`redis`) and ensuring the container included the required `curl` utility for health checks, the staging environment was able to connect to Redis and operate correctly.

---

## Task 3: Incident Investigation

See `INCIDENT.md`

---

## Production Readiness

> If this project had to run in production serving real users, what are 3 things you'd change or add?

These are the 3 biggest issues that could happen in production:

#1 - You lose all data if Redis crashes
#2 - You don't know there's a problem until users complain
#3 - Too much traffic crashes everything

Solutiuon : 

1. **Backup Redis Data Regularly** - Right now, if Redis crashes, all the shortened URLs are lost. In production, we should automatically save Redis data to disk at scheduled times (like at 3 AM when fewer users are active) so we don't lose user data if something goes wrong.

2. **Add Alerts and Monitoring** - We need to watch the system continuously and get notified when something is wrong. For example, if Redis becomes slow (like what happened on March 5th), we should get an alert immediately so we can fix it before users notice. Use tools like AWS CloudWatch to track system health.

3. **Limit How Many Requests Users Can Make** - If too many users try to use the service at once, the server can crash. We should add rate limiting so each user can only make a certain number of requests per minute. This way, the service stays up for everyone instead of crashing for everyone.


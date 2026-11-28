# Project Dawn — Shine Cartel Backend
## Task 1: Backend Foundation and Database Architecture

### Purpose
This repository is the starting point for Task 1. Establish a reliable FastAPI application foundation and relational persistence layer that later Shine Cartel tasks can build on.

The full integration example supplied separately is a reference for the intended wider e-commerce backend. It is not the Task 1 starting code and must not be copied wholesale into this repository.

### Task 1 scope
1. Audit the supplied starter repository and record defects that prevent reliable startup or future extension.
2. Establish validated application configuration using environment variables. Keep secrets out of source control and provide safe example values.
3. Repair application bootstrap so the FastAPI app starts without importing modules that do not exist in the starter.
4. Implement SQLModel/SQLAlchemy database engine and session lifecycle with explicit configuration, connection health handling, and safe defaults.
5. Establish a consistent declarative metadata/model registration strategy.
6. Implement the initial persistence models needed for the shared identity and product catalogue foundation:
   - User and role foundation (no complete authentication workflow in this task).
   - Refresh-token persistence only if required by the chosen model boundary; do not implement login/refresh endpoints yet.
   - Product, product variant, and product sub-variant foundations.
   - Appropriate UUID primary keys, foreign keys, uniqueness rules, nullability, timestamps, and indexes.
7. Connect Alembic to the application's metadata and produce the first reproducible migration.
8. Add focused tests for configuration, database session behavior, model constraints/relationships, and application health/startup.
9. Correct the existing Makefile commands that are necessary to run the Task 1 checks and migrations. Do not introduce Docker/CI/CD implementation in this task unless required to validate the foundation.

### Explicitly out of scope
- Complete registration/login, OAuth, JWT lifecycle, OTP and role enforcement (Task 2).
- Product CRUD APIs, catalog APIs, bundles, reviews and image upload (later commerce task).
- Cart, checkout, inventory reservation, orders, Paystack and refunds (later commerce task).
- Shade Finder matching algorithm.
- Community posts, comments, reactions and moderation.
- Admin sales analytics.
- Full Docker/CI/CD production delivery.

### Engineering expectations
- Preserve the existing repository where practical; avoid a gratuitous rewrite.
- Separate configuration, database setup, models, and application bootstrap cleanly.
- Use migrations as the schema source of truth; do not rely on create_all as a production migration strategy.
- Never commit real credentials or production secrets.
- Make database transactions explicit and ensure sessions are closed reliably.
- Document assumptions where product requirements are not supplied.
- Do not claim tests passed unless they were actually run and their results captured.

### Completion criteria
- The FastAPI application imports and starts in the documented local environment.
- Configuration validation fails clearly when required settings are missing or malformed.
- The database engine and session dependency are configured consistently.
- SQLModel metadata includes all Task 1 models.
- Alembic can generate and apply the initial migration against a clean PostgreSQL database.
- Tests cover the critical foundation behavior.
- README documents setup, environment variables, migration commands, tests, and known limitations.

### Handoff contract
The completed Task 1 repository ZIP becomes the sole code input for Task 2. Task 2 must extend this repository rather than restart from the original starter.

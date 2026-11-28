# Full Integration Example — Reference Notes

The separately supplied `theshinecarte-backend-main.zip` is a reference implementation for the wider Shine Cartel backend. It is not the Task 1 starter repository.

The inspected reference includes:
- FastAPI application and routers for authentication, users, products, bundles, catalog, images, carts, orders, payments, reviews, and dashboard reporting.
- SQLModel entities for users, refresh tokens, products, variants, sub-variants, bundles, orders, payments, refunds, webhook events, carts, cart items, reviews, and email verification.
- Inventory and payment lifecycle services, including Paystack integration.
- Alembic migrations, Dockerfile, Docker Compose, and a Makefile.

The reference archive does not include implemented Shade Finder or Community modules.

Use the reference to understand the intended broader domain and to inform future staged work. Do not copy the whole implementation into Task 1. Task 1 is deliberately limited to the application foundation and initial shared persistence model.

Reference-derived design points to evaluate (not blindly reproduce):
1. SQLModel is used for persistence and typed data models.
2. Product variants and sub-variants represent selectable product options.
3. Order/payment lifecycle logic is separated into services in the reference.
4. Inventory and payment state changes require transactional and idempotency safeguards in later tasks.
5. Alembic migrations are present and should be treated as the schema evolution mechanism.
6. The reference contains deployment files, but Task 1 does not implement full deployment.

Any difference between the reference and the actual product requirements must be documented and resolved deliberately.

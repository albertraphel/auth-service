## Database Ownership

- Database: auth_db
- Application user: auth_app
- Database type: PostgreSQL
- Local connection: localhost:5433
- Docker connection: postgres:5432

Auth Service exclusively owns authentication and identity data.

The service must not directly access tables belonging to Customer,
Order, Inventory, Payment or any other microservice.

Database schema changes are managed through versioned migrations.
See US-012.
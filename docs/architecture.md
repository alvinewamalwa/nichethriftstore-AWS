# Niche Thrift Store — System Architecture

## 1. Overview

Niche Thrift Store is a server-rendered e-commerce application built with Python, Flask and SQLite. It is deployed on AWS Lightsail and uses Amazon S3 for product image storage.

The platform supports public product browsing, product availability, administrator-managed inventory, customer orders and reservations.

The application has supported over 200 successful sales.

## 2. Production Architecture

The production environment runs on an Ubuntu server hosted by Amazon Lightsail.

| Component | Responsibility |
|---|---|
| AWS Lightsail | Hosts the production application and database |
| Ubuntu Linux | Operating system and server environment |
| Nginx | Handles incoming web traffic and acts as a reverse proxy |
| Gunicorn | Runs the Flask application as the WSGI application server |
| Flask | Handles application routes, business logic and requests |
| SQLite | Stores products, orders, order items and administrator records |
| Amazon S3 | Stores product images |
| DuckDNS | Resolves the application hostname to the server's public IP |
| Let's Encrypt | Provides TLS certificates for HTTPS |

## 3. Production Request Flow

1. A customer accesses the application through its DuckDNS hostname.
2. DNS resolves the hostname to the Lightsail static public IPv4 address.
3. The browser establishes an HTTPS connection with the server.
4. Nginx receives the incoming request.
5. Nginx forwards the request to Gunicorn through the local interface at `127.0.0.1:8000`.
6. Gunicorn passes the request to the Flask application.
7. Flask processes the request and interacts with SQLite when database operations are required.
8. Flask returns the appropriate response through Gunicorn and Nginx to the customer.

Product images are stored separately in Amazon S3 and referenced by the application.

## 4. Application Structure

| Component | Responsibility |
|---|---|
| `app/__init__.py` | Creates and configures the Flask application |
| `app/db.py` | Manages SQLite connections and database operations |
| `app/schema.sql` | Defines database tables and constraints |
| `app/health.py` | Provides the application health endpoint |
| `app/shop/` | Contains public shop functionality |
| `app/admin/` | Contains administrator functionality |
| `app/templates/` | Contains server-rendered HTML templates |
| `app/static/` | Contains static application assets |
| `tests/` | Contains automated application and database tests |

## 5. Data Storage

### SQLite

SQLite is hosted on the Lightsail instance and stores:

- Products and inventory information.
- Product image references.
- Customer orders.
- Order items.
- Administrator accounts.

Foreign-key enforcement is enabled on database connections.

### Amazon S3

Amazon S3 stores product image objects independently of the application server.

The application maintains image references and uses the corresponding S3 URLs when displaying product images.

This separates product media storage from the compute environment.

## 6. Production Service Management

The production application runs through Gunicorn, managed by systemd.

- Gunicorn runs with one worker and two threads.
- The application listens on `127.0.0.1:8000`.
- Nginx acts as the public-facing reverse proxy.
- systemd manages the application service lifecycle.
- HTTPS is provided through Nginx and Let's Encrypt certificates.

The production application currently runs directly on the Lightsail host rather than inside a Docker container.

## 7. Local Containerisation Environment

Docker is used locally for development and testing.

The local container environment includes:

- A custom image based on Python Alpine.
- Gunicorn as the application server inside the container.
- A dedicated non-root application user.
- Docker Compose for service management.
- Bind-mounted application data for persistence.
- Environment-based application configuration.
- Dropped Linux capabilities.
- `no-new-privileges` security configuration.
- Docker health checks and a restart policy.

The local Docker environment is separate from the live AWS production deployment.

Production has not been migrated to Docker.

## 8. Security Architecture

### Application security

- Administrator authentication.
- Werkzeug password hashing.
- Authentication checks on protected administrative routes.
- CSRF protection for form submissions.
- Parameterised SQL queries.
- Secure session-cookie attributes.
- Validation of uploaded product images.
- Maximum upload-size restrictions.

### Infrastructure and transport security

- SSH-based remote administration.
- Firewall rules controlling inbound access.
- HTTPS using Let's Encrypt certificates.
- HTTP-to-HTTPS redirection.
- Nginx reverse proxy configuration.

### Container security

- Non-root application execution.
- Dropped Linux capabilities.
- `no-new-privileges`.
- Exclusion of sensitive files from Docker build contexts.
- Docker Scout image vulnerability assessment.

## 9. Operational Reliability

The production application uses systemd to manage the Gunicorn service.

The application also has a health endpoint for checking application and database availability.

Operational considerations include:

- Database backup and recovery.
- Persistent application data.
- Service availability.
- Application logs.
- TLS certificate renewal.
- Container health monitoring in the local development environment.

Docker health checks are used locally and do not currently monitor the production host deployment.

## 10. Architecture Boundary

The project has two distinct execution environments:

| Environment | Deployment model |
|---|---|
| AWS production | Lightsail, Ubuntu, Nginx, Gunicorn and systemd |
| Local development | Docker and Docker Compose |

The production architecture described here reflects the deployed system. Docker is documented as a local development and testing capability, not as an existing production deployment.

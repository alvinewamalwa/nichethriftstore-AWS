# Niche Thrift Store — AWS-Hosted E-Commerce Platform

Niche Thrift Store is a production e-commerce application I developed and operate using Python, Flask and AWS infrastructure.

The platform supports product discovery, inventory management, customer orders and reservations. It has supported over 200 successful sales.

I use this project to develop practical experience in AWS infrastructure, Linux administration, cloud networking, application security, deployment, containerisation and operational reliability.

**Live application:** https://nichethriftstore.duckdns.org

## Production Architecture

The production application runs on an Ubuntu instance hosted on Amazon Lightsail. Nginx handles incoming web traffic and forwards application requests to Gunicorn, which runs the Flask application.

SQLite stores application and transaction records, while Amazon S3 provides object storage for product images.

### Production request flow

1. A customer accesses the application through its DuckDNS hostname.
2. DNS resolves the hostname to the Lightsail static public IP address.
3. Nginx receives the incoming HTTPS request.
4. Nginx forwards the application request to Gunicorn over localhost.
5. Gunicorn runs the Flask application.
6. Flask processes the request and reads or updates application data in SQLite.
7. Product image references point to objects stored in Amazon S3.

### AWS infrastructure

| Component | Implementation |
|---|---|
| Cloud platform | Amazon Web Services |
| Compute | Amazon Lightsail |
| Operating system | Ubuntu Linux |
| Web server / reverse proxy | Nginx |
| WSGI application server | Gunicorn |
| Application framework | Python and Flask |
| Database | SQLite |
| Object storage | Amazon S3 |
| DNS | DuckDNS |
| HTTPS certificates | Let's Encrypt |
| Service management | systemd |

## Technology Stack

- **Backend:** Python, Flask
- **Database:** SQLite
- **Frontend:** HTML, CSS, Jinja
- **Application server:** Gunicorn
- **Web server:** Nginx
- **Cloud:** AWS Lightsail and Amazon S3
- **Containerisation:** Docker and Docker Compose
- **Testing:** pytest
- **Image processing:** Pillow
- **Version control:** Git and GitHub

## AWS Cloud Infrastructure and Deployment

### Amazon Lightsail and Linux Administration

I provisioned and configured an Ubuntu instance on Amazon Lightsail to host the production application.

My infrastructure work includes:

- Provisioning and configuring a Linux cloud server.
- Assigning and using a static public IPv4 address.
- Administering the server remotely through SSH.
- Installing and configuring application dependencies.
- Managing application configuration through environment variables.
- Running and managing the production application using systemd.
- Maintaining the application in a live Linux environment.

### Nginx and Gunicorn

I configured Nginx and Gunicorn to separate incoming web traffic management from application execution.

- Configured Gunicorn as the Flask application's WSGI server.
- Configured Nginx as a reverse proxy.
- Bound Gunicorn to localhost rather than exposing the application server directly.
- Configured systemd to manage the Gunicorn service.
- Configured HTTPS and HTTP-to-HTTPS redirection through the web server.

### Amazon S3 Object Storage

I use Amazon S3 to store product images separately from the application server.

- Organised product images using S3 object keys.
- Integrated S3 image references with product records in SQLite.
- Used object URLs to make stored product images available to the application.
- Separated product media storage from the compute environment.

## Networking and Web Infrastructure

Working on the live deployment has given me practical experience with:

- **IP addressing:** Configuring and using a static public IPv4 address.
- **DNS:** Configuring DuckDNS to resolve the application hostname.
- **Ports and firewall rules:** Managing network access for SSH and web traffic.
- **HTTP and HTTPS:** Configuring secure web communication.
- **TLS:** Using Let's Encrypt certificates and automatic renewal.
- **HTTP redirection:** Redirecting HTTP requests to HTTPS.
- **Reverse proxying:** Forwarding requests from Nginx to Gunicorn.
- **Client-server architecture:** Understanding the request flow between the browser, DNS, web server and application.

## Application and Infrastructure Security

### Application Security

I implemented security controls to protect administrative functionality and application data.

- Administrator authentication and protected administrative routes.
- Werkzeug password hashing rather than plaintext password storage.
- CSRF protection for form submissions.
- Parameterised SQL queries.
- Secure session-cookie attributes, including HttpOnly, SameSite and Secure.
- Product and image-upload validation.
- Restrictions on accepted image formats and upload size.

### Linux Server and Transport Security

- SSH-based remote administration.
- Firewall access configuration.
- HTTPS using Let's Encrypt.
- Automatic TLS certificate renewal.
- systemd service management.

### Secrets and Repository Security

- Environment-based application configuration.
- Sensitive `.env` files excluded from version control.
- SQLite databases, backups and local working files excluded through `.gitignore`.
- `.dockerignore` used to prevent unnecessary and sensitive files entering the Docker build context.
- No application credentials or private production data intentionally committed to the repository.

## Local Containerisation with Docker

I also containerised the application locally to practise reproducible application environments, container operations and security hardening.

**This is a local development and testing environment. The live production application remains deployed directly on AWS Lightsail using systemd, Gunicorn and Nginx.**

### Docker Implementation

- Built a custom application image using Python 3.15 Alpine.
- Installed application runtime dependencies in the image.
- Configured Gunicorn as the container application server.
- Created and used a dedicated non-root application user.
- Used Docker Compose to manage the application container.
- Configured port mapping and persistent bind-mounted application data.
- Supplied application configuration through environment variables.
- Used `.dockerignore` to exclude unnecessary files and sensitive data.
- Dropped Linux capabilities and enabled `no-new-privileges`.
- Configured container health checks and a restart policy.

### Container Testing and Validation

I tested the containerised application independently of the live production deployment.

- Built and ran the application using Docker Compose.
- Verified HTTP responses and application health.
- Tested administrator authentication and dashboard access.
- Ran the automated test suite in an isolated container.
- Achieved **58 passing automated tests** on the final Alpine-based image.
- Verified non-root execution, container health and persistent application data.
- Tested a hardened container configuration using a read-only root filesystem and temporary filesystems.

### Docker Image Security Assessment

I used Docker Scout to assess the application image for known vulnerabilities.

- Compared vulnerability findings across Debian slim and Alpine base images.
- Evaluated image recommendations and package findings.
- Adopted Alpine after compatibility testing and regression validation.
- Reviewed vulnerability severity and outstanding package findings.

The final recorded scan reported zero critical, one high, two medium and one low finding. These results are a point-in-time assessment, not a claim that the image is vulnerability-free.

## Testing and Quality Assurance

I use pytest to validate application functionality and reduce regressions when making changes.

The containerised test environment has passed **58 automated tests**, alongside manual checks of application availability and administrator functionality.

## Operational Practices

My work on the project also includes:

- Managing the production application service with systemd.
- Reviewing application and service logs when troubleshooting.
- Maintaining persistent application data.
- Using Git to track and review changes.
- Applying application updates to the Lightsail server.
- Using fast-forward-only Git pulls during deployment.
- Reviewing changes with `git status` and `git diff` before committing.

## What This Project Demonstrates

Through developing and operating Niche Thrift Store, I have gained practical experience in:

- AWS cloud infrastructure and Lightsail administration.
- Linux server administration and SSH.
- Application deployment and service management.
- Nginx reverse proxy configuration and Gunicorn.
- Amazon S3 object storage.
- Cloud networking, DNS, IP addressing and firewall configuration.
- HTTPS and TLS certificate management.
- Application authentication and security controls.
- Environment-based configuration and secrets management.
- Docker, Docker Compose and container hardening.
- Container image vulnerability assessment with Docker Scout.
- Automated testing with pytest.
- Git-based development and deployment workflows.
- Maintaining a live application supporting real customer activity.

## Project Links

- **Live application:** https://nichethriftstore.duckdns.org
- **GitHub repository:** https://github.com/alvinewamalwa/NicheThriftStore-AWS
- **System architecture:** [docs/architecture.md](docs/architecture.md)

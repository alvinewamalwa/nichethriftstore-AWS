# Niche Thrift Store

A cloud-hosted e-commerce application deployed on AWS, built with Python, Flask and SQLite.

I developed and operate this project to gain practical experience in cloud infrastructure, Linux administration, networking, application security, containerisation and deployment.

The platform has supported over 200 successful sales.

## Technology Stack

- **Backend:** Python, Flask
- **Database:** SQLite
- **Frontend:** HTML, CSS, Jinja
- **Application server:** Gunicorn
- **Web server / reverse proxy:** Nginx
- **Cloud platform:** AWS
- **Compute:** Amazon Lightsail
- **Object storage:** Amazon S3
- **Containerisation:** Docker, Docker Compose
- **Testing:** pytest
- **Version control:** Git and GitHub
- **Domain:** DuckDNS
- **HTTPS:** Let's Encrypt

## Cloud Infrastructure and Deployment

### AWS Lightsail

- Provisioned and configured an Ubuntu cloud instance.
- Configured a static public IPv4 address.
- Administered the server remotely using SSH.
- Deployed and maintained the Flask application in a Linux production environment.
- Configured application dependencies and environment variables.
- Managed application processes and service availability using systemd.

### Gunicorn and Nginx

- Configured Gunicorn as the WSGI application server.
- Used Nginx as a reverse proxy to receive incoming HTTP/HTTPS requests and forward them to Gunicorn.
- Configured the application to run persistently through systemd.
- Separated application serving from incoming web traffic management.

### Amazon S3

- Used Amazon S3 for product image storage.
- Worked with S3 object keys and public image URLs.
- Integrated stored image references with product records in SQLite.
- Used object storage to separate product media from application compute resources.

## Containerisation with Docker

I containerised the application locally using Docker to establish a lightweight, reproducible runtime environment and gain practical experience with container security and deployment workflows.

- Built a custom Docker image using Python 3.15 Alpine.
- Installed only the application's direct runtime dependencies in the production image.
- Configured Gunicorn as the container's application server.
- Created a dedicated non-root application user.
- Used Docker Compose to manage the application service.
- Configured port mapping and persistent bind-mounted application data.
- Used `.dockerignore` to exclude unnecessary files, databases, secrets and development artifacts from the build context.
- Supplied application configuration through environment variables.
- Dropped unnecessary Linux capabilities and enabled `no-new-privileges`.
- Configured a Docker health check to monitor application availability.
- Used a restart policy to improve container recovery after process or container failure.

### Container Testing and Validation

- Built and ran the application locally using Docker Compose.
- Verified application availability through HTTP responses and the health endpoint.
- Tested administrator authentication and dashboard access.
- Executed the automated test suite in an isolated Docker container.
- Achieved **58 passing automated tests** on the final Alpine-based image.
- Verified non-root execution, container health and persistent application data.

### Image Security Assessment

- Used Docker Scout to inspect the container image for known vulnerabilities.
- Compared Debian slim and Alpine base-image vulnerability findings.
- Adopted Alpine after compatibility testing and regression validation.
- Final scan reported **zero critical vulnerabilities**, one high, two medium and one low finding.
- Identified outstanding package findings for further investigation and monitoring.

The production application currently runs on AWS Lightsail using Gunicorn and Nginx directly on the host. Docker is currently used for local containerisation and testing; the production deployment has not been migrated to containers.

## Networking and Web Infrastructure

- **IP addressing:** Configured and used a public static IP address.
- **DNS:** Configured DuckDNS to resolve a hostname to the server's public IP.
- **Ports and firewall rules:** Managed inbound access to services such as SSH and web traffic.
- **HTTP and HTTPS:** Configured encrypted communication using HTTPS.
- **TLS certificates:** Used Let's Encrypt certificates and automatic renewal.
- **HTTP redirection:** Configured HTTP-to-HTTPS redirection.
- **Reverse proxy:** Configured Nginx to forward client requests to Gunicorn.
- **Client-server architecture:** Worked with the request flow between browsers, DNS, the server, reverse proxy and Flask application.

## Security Implementation

### Application Security

- Implemented administrator authentication.
- Used Werkzeug password hashing instead of storing plaintext administrator passwords.
- Protected administrative routes using authentication checks.
- Configured session-cookie security attributes: HttpOnly, SameSite and Secure.
- Integrated CSRF protection for form submissions.
- Used parameterized SQL queries.
- Validated product information and uploaded images.
- Restricted accepted image formats and enforced a maximum upload size.

### Server and Transport Security

- Used SSH for remote server administration.
- Configured firewall access rules.
- Enabled HTTPS using Let's Encrypt.
- Configured certificate renewal and HTTP-to-HTTPS redirection.
- Used systemd to manage the production application service.

### Secrets and Repository Security

- Used environment variables for sensitive configuration.
- Kept `.env` files out of version control.
- Excluded SQLite databases, backups and local working files using `.gitignore`.
- Used `.dockerignore` to prevent unnecessary and sensitive files from entering the Docker build context.
- Avoided committing credentials and private application data to GitHub.

## Git and Deployment Workflow

- Used Git for source-code version control.
- Maintained GitHub as the remote repository.
- Committed changes in manageable stages.
- Pulled application updates onto the Lightsail server.
- Used fast-forward-only pulls during deployment.
- Reviewed changes using Git status and diff before committing.

## What I Gained

Through this project, I developed practical experience in:

- AWS cloud infrastructure and Lightsail administration.
- Linux server administration and SSH.
- Application deployment using Gunicorn and Nginx.
- Docker image construction and container management.
- Docker Compose and persistent volumes.
- Cloud networking, DNS, IP addressing and firewall rules.
- HTTPS and TLS certificate management.
- Amazon S3 object storage.
- Application authentication and security controls.
- Environment-based configuration and secrets management.
- Automated testing with pytest.
- Git-based development and deployment workflows.

## Project Links

- **Live application:** https://nichethriftstore.duckdns.org
- **GitHub repository:** https://github.com/alvinewamalwa/nichethriftstore

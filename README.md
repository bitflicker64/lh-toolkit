# LibreHealth Toolkit

[![Build Status](https://gitlab.com/librehealth/lh-toolkit/badges/master/build.svg)](https://gitlab.com/librehealth/lh-toolkit/commits/master)
[![License](https://img.shields.io/badge/License-MPL%202.0-blue.svg)](LICENSE)

## Overview

**LibreHealth Toolkit** is a comprehensive software API and user interface framework designed to build robust electronic health record (EHR) systems. Based on the OpenMRS platform, it provides healthcare organizations with the tools necessary to manage patient data, clinical workflows, and health information systems.

**Canonical Repository:** https://gitlab.com/librehealth/toolkit/lh-toolkit

## Features

- **Modular Architecture**: Extensible API with plugin support for custom modules
- **Web-Based Interface**: Browser-accessible EHR system with responsive design
- **Data Management**: Patient records, observations, encounters, and clinical data
- **HL7 Support**: Industry-standard health information exchange protocol integration
- **REST API**: Comprehensive RESTful web services for third-party integrations
- **Multi-language Support**: Internationalization and localization capabilities
- **Liquibase Integration**: Database schema versioning and migration management

## Documentation

For comprehensive documentation, tutorials, and guides, visit:  
**http://toolkit.librehealth.io**

## Quick Start

### Prerequisites

- **Java**: JDK 8 or higher
- **Maven**: 3.x or higher
- **MySQL**: 5.6 or higher
- **Docker** (optional): For containerized deployment

### Building from Source

```bash
# Clone the repository
git clone https://github.com/LibreHealthIO/lh-toolkit.git
cd lh-toolkit

# Build with Maven
mvn clean package

# Skip tests for faster build
mvn clean package -DskipTests
```

### Using Docker

```bash
# Build and run with Docker Compose
docker-compose up

# For development environment
docker-compose -f docker-compose.dev.yml up
```

### Using Vagrant

```bash
# Start the Vagrant environment
vagrant up

# SSH into the VM
vagrant ssh
```

## Project Structure

```
lh-toolkit/
├── api/              # Core Java API and resource files
├── web/              # Web application Java sources
├── webapp/           # JSP files and web resources
├── puppet/           # Puppet scripts for deployment automation
├── docker/           # Docker configuration files
├── test/             # Shared testing tools and utilities
├── release-test/     # Cucumber/Selenium integration tests
├── tools/            # Build-time meta code (doclets, etc.)
├── pom.xml           # Maven project configuration
└── liquibase.build.xml  # Database migration scripts
```

### Directory Descriptions

| Directory | Description |
|-----------|-------------|
| **api/** | Java API and resource files for building the core JAR |
| **web/** | Java sources used in the web application layer |
| **webapp/** | JSP files and web assets for building the WAR file |
| **puppet/** | Puppet automation scripts for local development and deployment |
| **docker/** | Docker configuration and containerization files |
| **test/** | Maven project with shared testing utilities |
| **release-test/** | Daily Cucumber/Selenium integration tests against running applications |
| **tools/** | Compile-time utilities that don't ship in binaries |

## Technology Stack

- **Language**: Java (95.9%)
- **Build Tool**: Maven
- **Web Framework**: Spring MVC
- **Database**: MySQL with Liquibase migrations
- **Testing**: JUnit, Cucumber, Selenium
- **DevOps**: Docker, Vagrant, Puppet
- **CI/CD**: GitLab CI, Travis CI

## Development

### Development Environment Setup

See our comprehensive [CONTRIBUTING.md](CONTRIBUTING.md) guide for:
- Development environment setup
- Code style guidelines
- Testing requirements
- Pull request process
- Community communication channels

### Running Tests

```bash
# Run all tests
mvn test

# Run specific test class
mvn test -Dtest=YourTestClass

# Run integration tests
mvn integration-test
```

### REST API Access

The platform provides a REST API for programmatic access:

- **Documentation**: https://wiki.openmrs.org/x/P4IaAQ
- **Endpoint**: `http://localhost:8080/openmrs/ws/rest/v1/`

## Deployment

### Production Deployment

For production deployments, refer to:
1. Build the WAR file: `mvn clean package`
2. Deploy `webapp/target/lh-toolkit.war` to your servlet container
3. Configure database connection in `properties.xml`
4. Start your application server

### Configuration Files

- **pom.xml**: Maven build configuration
- **properties.xml**: Runtime application properties
- **liquibase.build.xml**: Database schema management
- **.gitlab-ci.yml**: GitLab CI pipeline configuration

## Community & Support

- **Website**: http://toolkit.librehealth.io
- **Mailing List**: [LibreHealth Forums](https://forums.librehealth.io/)
- **Chat**: Join us on Chat
- **Issue Tracker**: [GitHub Issues](https://github.com/LibreHealthIO/lh-toolkit/issues)

## Contributing

We welcome contributions from the community! Please see [CONTRIBUTING.md](CONTRIBUTING.md) for guidelines on:

- Code contribution workflow
- Coding standards and best practices
- Bug reporting
- Feature requests
- Documentation improvements

## License

This project is licensed under the **Mozilla Public License v2.0** (MPL-2.0).  
See the [LICENSE](LICENSE) file for details.

LibreHealth Toolkit is also distributed under the terms of the Healthcare Disclaimer located at http://openmrs.org/license.

## Acknowledgments

LibreHealth Toolkit is based on the OpenMRS platform and benefits from contributions by the global health informatics community.

---

**LibreHealth EHR™** is a registered trademark of LibreHealth.  
For more information, visit: https://librehealth.io

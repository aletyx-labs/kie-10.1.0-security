# Security Example

This example shows the security features that come with Apache KIE. It demonstrates how to get an access token and how to use it to interact with the Apache KIE  application. It also shows how to configure your application and how to use the Management Console.

## Enabling OpenID Connect (OIDC)

To enable OIDC we must configure our project by adding properties to the `src/main/resources/application.properties` file.

```properties
# Enabling OIDC
quarkus.oidc.enabled=true
quarkus.oidc.auth-server-url=http://127.0.0.1:8180/realms/kie
quarkus.oidc.discovery-enabled=true
quarkus.oidc.tenant-enabled=true
quarkus.oidc.client-id=kie-app
quarkus.oidc.credentials.secret=secret
quarkus.oidc.application-type=service
quarkus.http.auth.permission.authenticated.paths=/*
quarkus.http.auth.permission.authenticated.policy=authenticated
quarkus.http.auth.permission.public.paths=/q/*,/docs/*,/oidc/info
quarkus.http.auth.permission.public.policy=permit
```

## Infrastructure Requirements

The example provides a `docker-compose.yml` file to help bootstrap the Infrastructure Services. This example will start:

- **Keycloak** service on port 8180 (used by kie-service-1)
- **PostgreSQL** database on port 5432
- **pgAdmin** instance on port 8055
- **Apache KIE application** (kie-service-1) on port 8081
- **Management Console** on port 8380

**NOTE:** Integrating the Apache KIE application with the Keycloak instance requires running docker compose with proper host network configuration. This is only necessary for this example, where everything is running on the same host. In production environments each application should have their own domain/host.

## Running

### Prerequisites

- Java 17 installed
- Environment variable `JAVA_HOME` set accordingly
- Maven 3.9.6 installed
- Docker and Docker Compose to run the required example infrastructure

### Compile and Run using Docker Compose

The only mechanism available for running this example is via Docker Compose. To build and run:

1. **Build the project** with the container profile:
   ```bash
   mvn clean install -Pcontainer
   ```

2. **Start all services**:
   ```bash
   docker compose up
   ```

This will build the container image for `kie-service-1` and start all required services.

### Handling Services

- **To start the services**:
  ```bash
  docker compose up
  ```

- **To stop the services**: Hit `CTRL/CMD + C` in your terminal

- **To clean up**:
  ```bash
  docker compose down
  ```

### Important Note on Resource Usage

This example relies on multiple services running via Docker Compose, including Keycloak, PostgreSQL, pgAdmin, and the KIE service. Running all these services simultaneously requires a significant amount of system memory. If you experience frequent container restarts or failures without logs, it may indicate that your system is running out of memory.

**Recommendations:**
- Increase Docker's allocated memory for your Docker VM based on system configuration
- Close unnecessary applications to free up system resources before running the example

## Using

### Access Token

Once all services are up and running, you can authenticate the `kie-service-1` using the Keycloak available on port 8180. First, get the access token and set the `access_token_1` variable using `jq` to shorten our next requests (this isn't required, but helpful):

```bash
export access_token_1=$(\
    curl -X POST http://127.0.0.1:8180/realms/kie/protocol/openid-connect/token \
    -H 'content-type: application/x-www-form-urlencoded' \
    -d "client_id=kie-app" \
    -d "client_secret=secret" \
    -d "grant_type=password" \
    -d "username=jdoe" \
    -d "password=jdoe" \
    -d "scope=openid" | jq --raw-output '.access_token' \
)
```

**Important notes:**
- The request is made to `127.0.0.1` (localhost) as all services are running on the local machine
- We use the IP instead of `localhost` directly because the Apache KIE application expects a token that was obtained from the exact same URL in the `quarkus.oidc.auth-server-url` property from `application.properties`
- The request uses the Keycloak `kie` realm to get the token, passing the `client-id` (`kie-app`) and `secret` (`secret`)
- All these configurations are available in `docker-compose/keycloak-realm-1/kie.json`

You can get the user information by making a request to Keycloak:

```bash
curl -X GET "http://127.0.0.1:8180/realms/kie/protocol/openid-connect/userinfo" \
-H "Authorization: Bearer $access_token_1"
```

**NOTE:** The access token is configured to expire in 5 minutes.

### Refresh Token

The refresh token is available in the same request as the Access Token. To extract it:

```bash
export refresh_token_1=$(\
    curl -X POST http://127.0.0.1:8180/realms/kie/protocol/openid-connect/token \
    -H 'content-type: application/x-www-form-urlencoded' \
    -d "client_id=kie-app" \
    -d "client_secret=secret" \
    -d "grant_type=password" \
    -d "username=jdoe" \
    -d "password=jdoe" \
    -d "scope=openid" | jq --raw-output '.refresh_token' \
)
```

**NOTE:** The refresh token is configured to expire in 30 minutes.

With the refresh token, you can get a new access token:

```bash
curl -X POST "http://127.0.0.1:8180/realms/kie/protocol/openid-connect/token" \
     -H "Content-Type: application/x-www-form-urlencoded" \
     -d "grant_type=refresh_token" \
     -d "client_id=kie-app" \
     -d "client_secret=secret" \
     -d "refresh_token=$refresh_token_1"
```

### Requests to the Apache KIE Application

With the access token, you have access to the entire Apache KIE application API. You just need to pass the `Authorization` header.

**To get the processes:**

```bash
curl -X GET -H "Authorization: Bearer $access_token_1" http://localhost:8081/hiring
```

**To create a new process:**

```bash
curl -X POST "http://localhost:8081/hiring" \
     -H "Content-Type:application/json" \
     -H "accept: application/json" \
     -H "Authorization: Bearer $access_token_1" \
     -d '{"candidateData": { "name": "Jon", "lastName": "Snow", "email": "jon@snow.org", "experience": 5, "skills": ["Java", "Fencing"]}}'
```

**NOTE:** For debugging purposes, you can add `--dump-header -` to the curl command: `curl --dump-header - -X GET ...`

### Connecting to the Apache KIE Application in the Management Console

The Management Console is available when running with Docker Compose. After starting all services, open the Management Console at http://localhost:8380 and click on the **+ Connect to a runtime…** button. Fill in the required information in the modal:

**kie-service-1:**
- **Alias:** kie-service-1
- **URL:** http://localhost:8081

Login with user `jdoe` and password `jdoe`.

If your runtime uses OpenID Connect authentication, you should be redirected to the Identity Provider (IdP) login page or, if you're already logged in, redirected back to the Management Console.

Once logged in, the management pages will be displayed in the side menu, listing Process Instances, Jobs, and Tasks.


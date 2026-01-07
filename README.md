
# OpenID Connect with Flutter and Keycloak

This project demonstrates how to use OpenID Connect for authentication in a Flutter application with Keycloak as the identity provider.

## Project Structure

The project is divided into two main parts:

-   `app/`: A Flutter application that implements the OpenID Connect authentication flow.
-   `keycloak-docker/`: A Docker configuration to run a pre-configured Keycloak instance.

## Features

-   **Flutter App (`app/`):**
    -   Cross-platform (Android, iOS, Web, Linux, macOS, Windows).
    -   Uses the `openid_client` package to handle OIDC flows.
    -   Provides simple Login/Logout functionality.
    -   Connects to a Keycloak instance for authentication.

-   **Keycloak on Docker (`keycloak-docker/`):**
    -   Uses `docker-compose` for easy setup.
    -   Includes a pre-configured Keycloak realm (`myrealm`).
    -   The realm is configured with a public client (`myclient`) ready for the Flutter app.

## Getting Started

### Prerequisites

-   Flutter SDK
-   Docker and Docker Compose

### 1. Run Keycloak

First, start the Keycloak server using Docker Compose.

```sh
cd keycloak-docker
docker-compose up
```

This will start a Keycloak instance on `http://localhost:8080`.

-   **Keycloak Admin Console:** `http://localhost:8080`
-   **Admin username:** `admin`
-   **Admin password:** `admin`

The `myrealm` realm will be automatically imported with a client named `myclient`.

### 2. Run the Flutter App

Navigate to the `app` directory and run the Flutter application.

```sh
cd app
flutter pub get
flutter run
```

The app will launch, and you can use the "Login" button to authenticate against the local Keycloak instance.

## How it Works

The Flutter application uses the `openid_client` package to perform the OpenID Connect Authorization Code Flow with PKCE.

1.  When the user clicks "Login", the app creates an OpenID Connect client and initiates the authorization flow.
2.  The app opens a browser (or a webview) to the Keycloak login page.
3.  After the user authenticates, Keycloak redirects back to the app with an authorization code.
4.  The app exchanges the authorization code for a set of tokens (ID token, access token, refresh token).
5.  The app can then use the access token to make authenticated requests to a resource server or use the ID token to get user information.


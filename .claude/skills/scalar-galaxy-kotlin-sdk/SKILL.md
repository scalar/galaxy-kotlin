---
name: scalar-galaxy-kotlin-sdk
description: "Kotlin SDK for Scalar Galaxy API. Use when writing Kotlin code that calls Scalar Galaxy API with the com.scalar.galaxy package: installing it, constructing and authenticating the client, and calling API operations."
---

# Scalar Galaxy Kotlin SDK

Generated Kotlin client for Scalar Galaxy API, published as `com.scalar.galaxy`. Use the generated client instead of hand-writing HTTP requests.

## Install

Add the dependency to your Gradle build:

```kotlin
implementation("com.scalar.galaxy:galaxy-kotlin:0.1.0") // x-release-please-version
```

Or declare it in your Maven `pom.xml`:

```xml
<dependency>
  <groupId>com.scalar.galaxy</groupId>
  <artifactId>galaxy-kotlin</artifactId>
  <version>0.1.0</version> <!-- x-release-please-version -->
</dependency>
```

Or build the SDK from source, with JDK 21 installed:

```sh
./gradlew :galaxy-kotlin:build
```

## Client setup and authentication

```kotlin
import com.scalar.galaxy.client.GalaxyClient
import com.scalar.galaxy.client.okhttp.GalaxyOkHttpClient

val client: GalaxyClient =
    GalaxyOkHttpClient.builder().bearerAuth(System.getenv("BEARER_AUTH")).build()
```

Pass credentials to the client builder's setters, or call `fromEnv()` to read them from JVM system properties and environment variables. `builder()` reads no credential from either.

- `bearerAuth` — JWT Bearer token authentication. `fromEnv()` reads the `scalar.bearerAuth` system property, else the `BEARER_AUTH` environment variable.
- `basicAuthUsername` — Basic HTTP authentication. `fromEnv()` reads the `scalar.basicAuthUsername` system property, else the `BASIC_AUTH_USERNAME` environment variable.
- `basicAuthPassword` — Basic HTTP authentication. `fromEnv()` reads the `scalar.basicAuthPassword` system property, else the `BASIC_AUTH_PASSWORD` environment variable.
- `apiKeyHeader` — API key request header. `fromEnv()` reads the `scalar.apiKeyHeader` system property, else the `API_KEY_HEADER` environment variable.
- `apiKeyQuery` — API key query parameter. `fromEnv()` reads the `scalar.apiKeyQuery` system property, else the `API_KEY_QUERY` environment variable.
- `apiKeyCookie` — API key browser cookie. `fromEnv()` reads the `scalar.apiKeyCookie` system property, else the `API_KEY_COOKIE` environment variable.
- `oAuth2` — OAuth 2.0 authentication. `fromEnv()` reads the `scalar.oAuth2` system property, else the `SCALAR_O_AUTH2` environment variable.
- `openIdConnect` — OpenID Connect Authentication. `fromEnv()` reads the `scalar.openIdConnect` system property, else the `SCALAR_OPEN_ID_CONNECT` environment variable.

## Calling operations

```kotlin
import com.scalar.galaxy.client.GalaxyClient
import com.scalar.galaxy.client.okhttp.GalaxyOkHttpClient
import com.scalar.galaxy.models.planets.PlanetListParams

val client: GalaxyClient =
    GalaxyOkHttpClient.builder().bearerAuth(System.getenv("BEARER_AUTH")).build()

val params = PlanetListParams.builder().limit(10L).offset(0L).build()
val planet = client.planets().list(params)

println(planet)
```

Method names, parameter shapes, and response types are generated from the API description — do not guess them. Look up the exact call signature in [api.md](../../../api.md) before writing a call.

## Error handling

Non-success responses throw generated API errors. Error objects expose status, headers, response body, and request metadata where the target runtime supports it.

```kotlin
import com.scalar.galaxy.errors.GalaxyServiceException
import com.scalar.galaxy.models.planets.PlanetListParams

try {
    val params = PlanetListParams.builder().limit(10L).offset(0L).build()
    val planet = client.planets().list(params)
} catch (err: GalaxyServiceException) {
    println("${err.statusCode()} ${err.body()}")
    throw err
}
```

## Requirements

- Java 8 or later
- Kotlin 1.8 or later, when calling the SDK from Kotlin

## Reference files

- [README.md](../../../README.md) — full feature tour: client options, request options, retries and timeouts, webhooks, environments, file uploads, logging.
- [api.md](../../../api.md) — complete catalogue of every operation with request and response types.

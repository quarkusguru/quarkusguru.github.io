---
title: "Contract-First Mocks with Quarkus OpenAPI Generator Moqu"
date: 2026-12-28 09:45:00 -0300
tags: [quarkus, openapi, moqu, wiremock, rest-client, testing, contract-first]
description: "Use the examples in your OpenAPI spec as the single source for a generated REST client and a live mock server, in dev mode and in tests, without Docker, with the Quarkus OpenAPI Generator Moqu extension."
toc: true
author: Matheus Cruz
image: https://images.unsplash.com/photo-1762146828422-50a8bd416d3c?q=80&w=1335&auto=format&fit=crop&ixlib=rb-4.1.0&ixid=NHwxMjA3fDA%3D
---

## 1. Overview

An OpenAPI spec can do more than describe an API. With named **examples**, it also describes scenarios, such as a user that exists, a user that does not, or a request that fails. Each scenario has its own request and its own response, all in a single file.

The **Quarkus OpenAPI Generator** extensions put that file to work. The client extension generates a typed REST client from the spec, and the **Moqu** extension serves the examples from a WireMock server that runs with your application. Moqu also points the generated client at the mock, so you get the client, the mock server, and the test scenarios from one spec, in dev mode and in `@QuarkusTest`.

By the end of this tutorial, you will understand:
- How to describe success and error scenarios with OpenAPI examples
- How the generated client and the mock server work together from the same spec
- How to exercise the same scenarios in dev mode and in tests

## 2. Prerequisites

Before starting this tutorial, ensure you have:

- **Java 17 or later** and **Maven 3.9+** installed
- The **Quarkus CLI** ([installation guide](https://quarkus.io/guides/cli-tooling))
- Basic understanding of OpenAPI 3 and the Quarkus REST Client

## 3. Setting Up the Project

Create the application:

```shell
quarkus create app guru.quarkus:profiles \
    -x rest-jackson,rest-client-jackson,hibernate-validator
cd profiles
```

Add the client generator and Moqu to the `pom.xml`:

```xml
<dependency>
    <groupId>io.quarkiverse.openapi.generator</groupId>
    <artifactId>quarkus-openapi-generator</artifactId>
    <version>3.0.0.CR1</version>
</dependency>
<dependency>
    <groupId>io.quarkiverse.openapi.generator</groupId>
    <artifactId>quarkus-openapi-generator-moqu-wiremock</artifactId>
    <version>3.0.0.CR1</version>
</dependency>
```

Each extension has its own job, and both read the specs in `src/main/openapi` at build time:

- **`quarkus-openapi-generator`** generates the REST client. For each spec, it creates the client interfaces and the model classes, so you inject a typed client instead of writing one by hand.
- **`quarkus-openapi-generator-moqu-wiremock`** generates the mock. It turns the examples of each spec into WireMock stubs and serves them from an embedded server in dev mode and in tests.

You can use the client extension alone, and it calls whatever URL you configure. When both are present, Moqu recognizes the client generated from each spec and points it at the matching mock.

Now create the contract in `src/main/openapi/users-api.yaml`:

```yaml
openapi: 3.0.3
info:
  title: Users API
  version: 1.0.0
paths:
  /users/\{id}:
    get:
      operationId: getUserById   # Becomes the method name of the client
      tags:
        - users                  # Becomes the interface name (UsersApi)
      parameters:
        - name: id
          in: path
          required: true
          schema:
            type: integer
          examples:
            john:                # Request example "john": GET /users/1
              value: 1
            ghost:               # Request example "ghost": GET /users/99
              value: 99
      responses:
        "200":
          description: Ok
          content:
            application/json:
              schema:
                $ref: "#/components/schemas/User"
              examples:
                john:            # Answers the "john" request
                  value:
                    id: 1
                    name: John Doe
        "404":
          description: Not found
          content:
            application/json:
              examples:
                ghost:           # Answers the "ghost" request
                  value:
                    message: not found
components:
  schemas:
    User:
      type: object
      properties:
        id:
          type: integer
        name:
          type: string
```

Moqu pairs examples by **name**. The request example `john` (`GET /users/1`) is answered by the response example `john` (status `200`), and `ghost` (`GET /users/99`) is answered with a `404`.

Finally, fix the mock port in `src/main/resources/application.properties`, so the URLs in this tutorial stay stable:

```properties
# Dev mode only. Without it, Moqu picks a free port.
quarkus.openapi-generator.moqu.devservices.port=8089
```

## 4. Calling the Mock

Start the application with `quarkus dev`. Moqu logs what it did:

```
INFO  Moqu mock server started at http://localhost:8089 (1 specs, 2 stubs)
INFO  Moqu: REST client 'users_api_yaml' -> http://localhost:8089/users_api_yaml
```

Each spec is served under its **config key**, which by default is the file name with every non-alphanumeric character replaced by `_`. Let us call the mock directly:

```shell
curl http://localhost:8089/users_api_yaml/users/1
# Output: \{"id":1,"name":"John Doe"}

curl -i http://localhost:8089/users_api_yaml/users/99
# Output: HTTP/1.1 404 Not Found
#         ...
#         \{"message":"not found"}
```

## 5. Calling the Mock Through the Generated Client

Create `src/main/java/com/example/profiles/ProfileResource.java`, which uses the client generated from the spec:

```java
package com.example.profiles;

import jakarta.inject.Inject;
import jakarta.ws.rs.GET;
import jakarta.ws.rs.Path;
import jakarta.ws.rs.PathParam;
import jakarta.ws.rs.WebApplicationException;
import jakarta.ws.rs.core.Response;

import java.util.Map;

import org.eclipse.microprofile.rest.client.inject.RestClient;
import org.openapi.quarkus.users_api_yaml.api.UsersApi;
import org.openapi.quarkus.users_api_yaml.model.User;

@Path("/profiles")
public class ProfileResource {

    @Inject
    @RestClient
    UsersApi usersApi; // Generated from src/main/openapi/users-api.yaml

    @GET
    @Path("/\{id}")
    public Response profile(@PathParam("id") Integer id) {
        try {
            User user = usersApi.getUserById(id);
            return Response.ok(Map.of("displayName", user.getName())).build();
        } catch (WebApplicationException e) {
            if (e.getResponse().getStatus() == 404) {
                return Response.status(Response.Status.NOT_FOUND)
                        .entity(Map.of("error", "user not found"))
                        .build();
            }
            return Response.status(Response.Status.BAD_GATEWAY)
                    .entity(Map.of("error", "users API unavailable"))
                    .build();
        }
    }
}
```

We did not configure a URL for the client. Moqu sets `quarkus.rest-client.users_api_yaml.url` for us, so the HTTP call, the JSON mapping, and the error handling all run for real:

```shell
curl http://localhost:8080/profiles/1
# Output: \{"displayName":"John Doe"}

curl -i http://localhost:8080/profiles/99
# Output: HTTP/1.1 404 Not Found
#         ...
#         \{"error":"user not found"}
```

If you configure the URL yourself for the active profile, **your URL wins** and Moqu does not touch it. The [documentation](https://docs.quarkiverse.io/quarkus-openapi-generator/dev/moqu.html) covers the other wiring options.

## 6. Iterating in Dev Mode

Edit the examples in the spec, save the file, and send another request. Moqu rebuilds the stubs on the same port, with no restart.

The **Moqu Wiremock** page in the Dev UI (`http://localhost:8080/q/dev-ui`) shortens this loop. The **Endpoints** tab sends any example with one click:

<img src="/posts/contract-first-mocks-with-quarkus-openapi-generator-moqu/moqu-devui-endpoints.png" alt="Endpoints tab with the john example sent and its JSON response" width="2406" height="1072" loading="lazy"/>

The **Call log** tab shows which example answered each request. When nothing matched, it shows the closest stub and the reason:

<img src="/posts/contract-first-mocks-with-quarkus-openapi-generator-moqu/moqu-devui-call-log.png" alt="Call log with a 200 answered by john and a 404 showing the closest stub and the URL mismatch" width="2406" height="1072" loading="lazy"/>

There is also a **Contract** tab to edit the spec in the browser, and a **Download mappings** button to export the stubs to a standalone WireMock.

## 7. Testing

The same mock answers in `@QuarkusTest`, on a free port and with no extra configuration. Add AssertJ to the `pom.xml`:

```xml
<dependency>
    <groupId>org.assertj</groupId>
    <artifactId>assertj-core</artifactId>
    <scope>test</scope>
</dependency>
```

Then create `src/test/java/com/example/profiles/UsersApiTest.java`:

```java
package com.example.profiles;

import static org.assertj.core.api.Assertions.assertThat;
import static org.assertj.core.api.Assertions.assertThatThrownBy;

import jakarta.inject.Inject;
import jakarta.ws.rs.WebApplicationException;

import org.eclipse.microprofile.rest.client.inject.RestClient;
import org.junit.jupiter.api.Test;
import org.openapi.quarkus.users_api_yaml.api.UsersApi;

import io.quarkus.test.junit.QuarkusTest;

@QuarkusTest
class UsersApiTest {

    @Inject
    @RestClient
    UsersApi usersApi;

    @Test
    void johnExampleIsReturned() {
        assertThat(usersApi.getUserById(1).getName()).isEqualTo("John Doe");
    }

    @Test
    void ghostExampleIsANotFound() {
        assertThatThrownBy(() -> usersApi.getUserById(99))
                .isInstanceOf(WebApplicationException.class)
                .extracting(e -> ((WebApplicationException) e).getResponse().getStatus())
                .isEqualTo(404);
    }
}
```

Run the tests with `./mvnw test`. The test calls the client like production code does, against the same examples we used in dev mode.

## 8. Best Practices

- **Add one example per scenario, including errors.** Descriptive names such as `suspended-account` make the contract easier to read.
- **Set the real URL in the `%prod` profile.** Moqu only runs in dev mode and tests, so production needs a line such as `%prod.quarkus.rest-client.users_api_yaml.url=https://users.example.com`.
- **Keep some tests against the real API.** The mock answers what the examples say, so it does not prove that the provider behaves the same way.

## 9. Conclusion

In this tutorial, one OpenAPI spec gave us the REST client, the mock server, and the scenarios for our tests. To cover a new case, add a named example to the spec, and it is available in dev mode and in tests.

### 9.1. Further Reading

- [Quarkus OpenAPI Generator Moqu documentation](https://docs.quarkiverse.io/quarkus-openapi-generator/dev/moqu.html)
- [Quarkus OpenAPI Generator client documentation](https://docs.quarkiverse.io/quarkus-openapi-generator/dev/client.html)
- [Using the REST Client in Quarkus](https://quarkus.io/guides/rest-client)

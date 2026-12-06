# Copilot instructions

## Build and tests

This is a Java 17 Maven project; use the checked-in wrapper:

- Unix-like shells: `./mvnw clean package`
- PowerShell: `.\mvnw.cmd clean package`
- Run the test suite with `./mvnw test` or `.\mvnw.cmd test`.
- Run one test method with `./mvnw -Dtest=ParkEaseApplicationTests#contextLoads test` or `.\mvnw.cmd -Dtest=ParkEaseApplicationTests#contextLoads test`. Replace the class and method with the test being run.
- Run the app with `./mvnw spring-boot:run` or `.\mvnw.cmd spring-boot:run`.

There is no dedicated lint or formatting plugin configured in `pom.xml`.

## Repository paths in tools

This workspace is hosted on WSL2 and may be exposed through a `\\wsl.localhost\Ubuntu\...` path. For reading, searching, or editing files, prefer IntelliJ project-aware MCP tools or project-relative workspace paths over passing WSL UNC paths to generic file tools; those tools may resolve UNC paths differently.

- Use the opened repository root as `projectPath` when an IDE/MCP tool supports it, and use project-relative file paths (for example, `src/main/java/...`) unless the tool explicitly requires an absolute path.
- Resolve the root and path format from the current workspace or tool documentation; do not hard-code a machine-specific absolute path or guess a nested root.
- If a path-related call fails, check the reported root, target path, and whether the tool expects an absolute or project-relative path. Correct the path before retrying; do not repeat an unchanged failing call. If the corrected call still fails, report the error rather than looping.

## Architecture

The application starts in `ParkEaseApplication` and uses a conventional Spring MVC flow: controllers expose `/api/v1` endpoints, accept request DTOs, delegate business logic to services, and return response DTOs. Services use Spring Data JPA repositories to persist the `User`, `ParkingLot`, `ParkingSlot`, and `Booking` entities in MySQL; `GlobalExceptionHandler` maps selected application exceptions to HTTP responses.

Booking and payment form one lifecycle across `BookingService`, `PaymentService`, and `BookingScheduler`. A new booking reserves its slot and begins in `PENDING_PAYMENT`; payment orders and signature verification are handled by Razorpay integration. Scheduled jobs expire unpaid bookings and complete expired bookings, releasing the slot. Slot-release paths publish `ParkingSlotAvailableEvent`; `SlotAvailabilityListener` sends the update to WebSocket subscribers on `/topic/slot-available`.

Authentication is session-cookie based, with `USER`, `OWNER`, and `ADMIN` roles. `DevSecurityConfig` and `ProdSecurityConfig` are profile-specific security and CORS configurations; keep endpoint authorization behavior consistent between them when changing API access. Profile-specific database settings live in `application-dev.properties` and `application-prod.properties`; Razorpay and database settings are supplied through environment-backed properties rather than hard-coded credentials.

## Repository conventions

- Keep HTTP mapping and authentication-context handling in controllers; pass the authenticated username to services for ownership checks and user-scoped operations.
- Put business rules and transaction boundaries in services. Booking state changes and related slot availability updates are coupled, and availability events are published when a slot is released.
- Use request/response DTOs at the API boundary rather than exposing JPA entities. Existing DTO/entity conversion is explicit in service mapping methods.
- Repositories extend `JpaRepository` and use Spring Data derived query method names for lookups.
- JPA enums such as booking status are stored by name (`EnumType.STRING`); preserve enum values and lifecycle transitions when changing persisted state.

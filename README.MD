# AuthService

An ASP.NET Core 8 authentication API. It registers users, checks credentials, issues short-lived JWT access tokens, and uses database-backed refresh tokens carried in an HttpOnly cookie.

## Architecture

```text
HTTP request
    AuthController
        IAuthService ── AuthService ── AppDbContext ── MySQL
        ITokenService ─ TokenService ─ AppDbContext ── MySQL
```

- **`Program.cs`** configures controllers, Swagger (development only), the MySQL EF Core context, and scoped implementations of `IAuthService` and `ITokenService`. It binds the `Jwt` configuration section to `JwtSettings`, enables HTTPS redirection and authorization middleware, then maps controllers.
- **`AuthController`** is the HTTP boundary at `/api/auth`. It reads request data, calls the appropriate service, writes/deletes the refresh-token cookie, and maps service results to HTTP responses.
- **`IAuthService` / `AuthService`** handle registration and credential verification. They use EF Core to find or save users and call `ITokenService` to issue tokens.
- **`ITokenService` / `TokenService`** create JWTs and refresh-token records, check refresh-token validity, issue a new access token from a valid refresh token, and revoke refresh tokens.
- **`AppDbContext`** exposes the `Users` and `RefreshTokens` tables and configures each refresh token to belong to one user. Deleting a user cascades to their refresh tokens.

## Request flows

### Register — `POST /api/auth/register`

1. Send JSON with `email` and `password` (`RegisterRequest`).
2. `AuthService.RegisterAsync` looks for an existing user with that email. If found, it should raise a duplicate-email error rather than return a nullable result.
3. Otherwise it hashes the password with BCrypt, creates an active `User`, and saves it.
4. It asks `TokenService` to create an access token and a refresh token for the new user.
5. The controller returns **201 Created** with `{ "accessToken": "..." }`. It places the refresh token in the `refreshToken` cookie.
6. If the email already exists, the duplicate-email error should be translated to an appropriate client error response.

### Login — `POST /api/auth/login`

1. Send JSON with `username` and `password` (`LoginRequest`). Despite the property name, `username` is looked up as the user's email.
2. `AuthService.LoginAsync` finds the user by email and verifies the supplied password against the stored BCrypt hash. A missing user or wrong password should raise an authentication error rather than return a nullable result.
3. On success, it creates a new access token and a new refresh-token record.
4. The controller returns **200 OK** with `{ "accessToken": "..." }` and sets the refresh-token cookie. The authentication error should be translated to **401 Unauthorized** without exposing whether the email or password was incorrect.

### Refresh access token — `POST /api/auth/refreshtoken`

1. The client sends the `refreshToken` cookie.
2. The controller passes its value to `TokenService.NewAccessToken`.
3. The service checks that the matching database record is not revoked and has not expired, loads its user, and creates a fresh access JWT.
4. The response is **200 OK** with `{ "accessToken": "..." }`. A missing, invalid, expired, or revoked token (or missing user) produces **400 Bad Request**.

This flow does not rotate the refresh token: it leaves the existing cookie and database record unchanged.

### Logout — `POST /api/auth/logout`

1. The client sends the `refreshToken` cookie.
2. `TokenService.InvalidateAccessToken` checks that the refresh token is still valid, sets its `RevokedAt` timestamp, and saves the change.
3. On success, the controller deletes the cookie and returns **200 OK**. If the cookie is missing or the token cannot be invalidated, it returns **400 Bad Request**.

The method is named `InvalidateAccessToken`, but it revokes the **refresh token**. Already-issued access JWTs are not stored or revoked by this operation; they expire on their own.

## Models and DTOs

- **`User`**: database entity with `Id`, `Email`, BCrypt `PasswordHash`, UTC `CreatedAt`, `IsActive`, and its collection of `RefreshTokens`. Registration sets `IsActive` to `true`; current login/token code does not check this flag.
- **`RefreshToken`**: database entity with its token string, owning `UserId`/`User`, creation and expiry timestamps, and nullable `RevokedAt`. `IsRevoked` is derived from whether `RevokedAt` is set. Token validity checks use the token string, `RevokedAt == null`, and `ExpiresAt > DateTime.UtcNow`.
- **`LoginRequest`**: `Username` and `Password`; `Username` currently means email.
- **`RegisterRequest`**: `Email` and `Password`.
- **`LoginRegisterResultDto`**: internal service result containing both the access-token string and refresh-token entity. The controller sends the access token in the response body and the refresh token in a cookie, not in the JSON body.
- **`LoginResponse` / `RefreshTokenResponse`**: API response DTOs containing an `AccessToken`.
- **`JwtSettings`**: binds the configured JWT `Secret`, `Issuer`, and `Audience`.

## Token behavior

- Access tokens are signed using HMAC-SHA256 with the configured secret. They contain the user's ID as the `sub` claim and email as the `email` claim, use the configured issuer and audience, and expire after **15 minutes**.
- Refresh tokens are generated from 64 cryptographically random bytes, Base64-encoded, stored in the database, and expire after **30 days**.
- The refresh-token cookie is named `refreshToken` and is set `HttpOnly`, `Secure`, and `SameSite=None`, with expiry matching the database record.

## Configuration and persistence

Set `ConnectionStrings:DefaultConnection` and `Jwt:Secret`, `Jwt:Issuer`, and `Jwt:Audience` for the environment. Keep real credentials and signing secrets outside source control (for example, in user secrets or deployment environment variables). The development settings include a local MySQL connection example; the base settings leave connection and JWT values empty.

EF Core migrations define the MySQL schema. `Program.cs` does not apply migrations automatically, so apply the migrations as a deployment/setup step before using the endpoints.

## Current implementation boundaries

- The service creates JWTs, but `Program.cs` does **not** register JWT bearer authentication or call `UseAuthentication()`. The middleware pipeline therefore does not validate these JWTs or populate an authenticated principal for protected endpoints yet.
- `UseAuthorization()` is present, but the current auth controller endpoints have no authorization attributes or policies.
- The DTOs do not define explicit validation attributes, and registration checks only for an existing email before saving.
- The intended failure flow is for auth-service failures (such as duplicate email or invalid credentials) to be raised as errors and translated to suitable HTTP responses, instead of using `null` as a failure result. The current service/controller implementation still needs to be updated to match this documented behavior.
- Refresh tokens are retained as their original Base64 token value in the database; a successful refresh issues only a new access token and does not rotate or extend the refresh token.
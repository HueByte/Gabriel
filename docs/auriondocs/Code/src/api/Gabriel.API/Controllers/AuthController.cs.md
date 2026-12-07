# AuthController

> **File:** `src/api/Gabriel.API/Controllers/AuthController.cs`  
> **Kind:** class

```csharp
[ApiController]
[Route("auth")]
public class AuthController : ControllerBase
```


Central authentication controller exposing the application's token-based auth surface. `AuthController` implements endpoints for user registration, login, token refresh, logout, token revocation, and a small `me` endpoint to return the current user's id and email; use this controller whenever you need the canonical server-side handlers for issuing, rotating, and revoking JWTs and refresh tokens for both browser and external clients.

## Remarks
`AuthController` is the single auth entrypoint for the app and is intentionally built to serve two audiences with one API shape: server-side web clients (which rely on HttpOnly cookies set by the controller) and external API clients (which read the returned tokens from the response body). To support dynamic hosting scenarios the controller reads `AuthOptions` through `IOptionsMonitor<AuthOptions>`, so feature flags like registration can be flipped at runtime without restarting the process. Authentication steps integrate with ASP.NET Core Identity (`UserManager<ApplicationUser>` and `SignInManager<ApplicationUser>`) for user management and lockout behavior, while `IJwtTokenService` centralizes token issuance, rotation, and revocation logic.

The controller purposely normalizes error paths to reduce information leakage: for example, a missing account and a bad password surface the same unauthorized response so callers cannot enumerate accounts. Registration surfaces Identity validation failures as a `DomainException` so callers receive a single, aggregated failure message from `CreateAsync` errors. Cookies are set using the project's `AuthCookies` helper in addition to returning a `JwtResponse` in the body — this dual strategy supports browser sessions (cookies) and programmatic clients (response body tokens).

## Notes
- The controller sets HttpOnly cookies AND returns a `JwtResponse` in the body for the same endpoints (`register`, `login`, `refresh`). Browser-based frontends should rely on cookies; non-browser clients should read the body.
- Registration can be disabled at runtime via `AuthOptions.RegistrationEnabled` (accessed through `IOptionsMonitor<AuthOptions>`); when disabled the controller returns a 403-style problem response and logs the attempt.
- `Login` uses `SignInManager.CheckPasswordSignInAsync(..., lockoutOnFailure: true)`, so repeated failed attempts will contribute to Identity's lockout counters.
- Identity validation failures during `Register` are aggregated and thrown as a `DomainException` (the controller does not silently swallow Identity errors).

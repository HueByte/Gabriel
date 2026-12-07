# ConversationsController

> **File:** `src/api/Gabriel.API/Controllers/ConversationsController.cs`  
> **Kind:** class

```csharp
[ApiController]
[Authorize]
[Route("conversations")]
public class ConversationsController : ControllerBase
```


Exposes the HTTP API surface for managing user conversations. Use `ConversationsController` when building or calling REST endpoints under the `conversations` route to list conversations, read a single conversation, create/rename conversations, and update conversation-specific assets such as avatars and skins. This controller is an authenticated API surface (annotated with `Authorize`) and delegates all business logic to the injected services (`IChatService`, `IAgentService`, `IGabrielSequenceService`, `IProjectService`).

## Remarks
This controller is a thin HTTP layer: it translates HTTP verbs and routes into calls on the domain services and shapes the returned domain objects into `ConversationResponse` DTOs. The controller intentionally keeps per-request orchestration (for example, loading a conversation's parent project via `LoadProjectAsync`) separate from domain logic so services can be reused by other callers. The `List` endpoint purposefully avoids eager-loading project information to prevent an N+1 query problem for sidebar rows; single-conversation endpoints call `LoadProjectAsync` to include `projectIsDefault` and `effectiveAvatarSeed` in responses. The static `SseJsonOpts` provides consistent JSON options for server-sent-event style responses elsewhere in the controller.

## Notes
- `ConversationsController` is decorated with `Authorize`, so all endpoints require an authenticated principal; authentication/authorization decisions are not implemented in the controller itself.
- The `List` action returns `ConversationResponse` objects with `includeMessages: false` (sidebar/summary shape) to avoid expensive payloads and N+1 project fetches; `Get` and `Create` return `includeMessages: true` to deliver full conversation contents.
- The `SetSkin` endpoint uses `PUT` semantics and accepts a `Gabriel.API.Contracts.Projects.SetSkinRequest`; pinning a conversation skin is meaningful only for standalone (default-project) conversations — skins on real-project conversations are ignored at render time (they are still persisted, however). 
- The `RerollAvatar` action updates the conversation's avatar seed via `IChatService.RerollAvatarAsync` and returns the conversation without messages (`includeMessages: false`).
- All controller methods accept a `CancellationToken` and forward it to service calls; callers can cancel long-running operations (e.g., sequence/generation requests) by cancelling the request token.
- The controller delegates all business behavior to the injected services (`IChatService`, `IAgentService`, `IGabrielSequenceService`, `IProjectService`); unit tests should mock those interfaces rather than the controller internals.

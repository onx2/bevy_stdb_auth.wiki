```mermaid
sequenceDiagram
    participant App
    participant Commands as StdbAuthCommands
    participant Task as Steam Auth Task
    participant Steam as Steamworks
    participant Auth as SpacetimeAuth
    participant World as Bevy World

    App->>Commands: login(Steam(options))
    Commands->>World: queue StartLoginCommand
    World->>Task: spawn acquire_session

    Task->>Steam: Client::init_app(app_id)
    Task->>Steam: request Web API ticket
    loop until callback or timeout
        Task->>Steam: run_callbacks()
        Steam-->>Task: TicketForWebApiResponse
    end

    Task->>Task: hex encode Steam ticket
    Task->>Auth: POST /oidc/token grant_type=urn:spacetimeauth:steam-ticket
    Auth-->>Task: token response
    Task->>Task: normalize session + credential material
    Task-->>World: login success

    World->>World: insert StdbAuthSession
    World->>World: insert internal credential material
    World->>App: StdbAuthSucceededMessage
```
```mermaid
sequenceDiagram
    participant App
    participant Commands as StdbAuthCommands
    participant Task as Native OIDC Task
    participant Keyring
    participant Browser
    participant Loopback as Loopback Listener
    participant Auth as SpacetimeAuth
    participant World as Bevy World

    App->>Commands: login(Oidc(options))
    Commands->>World: queue StartLoginCommand
    World->>Task: spawn acquire_session

    Task->>Task: validate loopback redirect_uri

    alt persistence feature enabled and stored refresh token exists
        Task->>Keyring: read refresh token best-effort
        Keyring-->>Task: refresh token
        Task->>Auth: POST /oidc/token grant_type=refresh_token
        Auth-->>Task: token response
        Task->>Task: normalize session + credential material
        Task-->>World: login success
    else no stored refresh or refresh failed
        Task->>Loopback: bind loopback listener
        Task->>Task: build auth URL with PKCE + state + nonce
        Task->>Browser: open authorization URL
        Browser->>Auth: authorize
        Auth-->>Browser: redirect to loopback callback
        Browser->>Loopback: GET /callback?code=...&state=...
        Loopback->>Task: callback request
        Task->>Task: validate callback origin/path/state
        Task->>Auth: POST /oidc/token grant_type=authorization_code
        Auth-->>Task: token response
        Task->>Task: normalize session + credential material
        Task-->>World: login success
    end

    World->>World: insert StdbAuthSession
    World->>World: insert internal credential material
    World->>Keyring: store refresh token best-effort
    World->>App: StdbAuthSucceededMessage

```
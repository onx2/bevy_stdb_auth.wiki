```mermaid
sequenceDiagram
    participant App
    participant Commands as StdbAuthCommands
    participant BrowserTask as Browser OIDC Task
    participant Storage as sessionStorage
    participant Location as window.location
    participant Auth as SpacetimeAuth
    participant Plugin as StdbAuthPlugin
    participant World as Bevy World

    App->>Commands: login(Oidc(options))
    Commands->>World: queue StartLoginCommand
    World->>BrowserTask: spawn acquire_session
    BrowserTask->>BrowserTask: build auth URL with PKCE + state + nonce
    BrowserTask->>Storage: store pending state, nonce, PKCE verifier, TTL
    BrowserTask->>Location: assign authorization URL

    Location->>Auth: browser navigates to authorization endpoint
    Auth-->>Location: redirect back with code/state
    Location->>App: app reloads on callback URL

    Plugin->>Plugin: request_browser_callback_resume
    Plugin->>Storage: check pending auth state
    Plugin->>Location: check code/error params
    Plugin->>World: spawn resume login task

    World->>BrowserTask: resume_session
    BrowserTask->>Storage: load pending state
    BrowserTask->>BrowserTask: validate state and callback
    BrowserTask->>Storage: remove pending state
    BrowserTask->>Location: clean OIDC callback URL
    BrowserTask->>Auth: POST /oidc/token grant_type=authorization_code
    Auth-->>BrowserTask: token response
    BrowserTask->>BrowserTask: normalize session + credential material
    BrowserTask-->>World: login success

    World->>World: insert StdbAuthSession
    World->>World: insert internal credential material
    World->>App: StdbAuthSucceededMessage

```
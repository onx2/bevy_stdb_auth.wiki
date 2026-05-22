```mermaid
sequenceDiagram
    participant App
    participant Commands as StdbAuthCommands
    participant World as Bevy World
    participant Task as Logout Task
    participant Keyring
    participant Provider as SpacetimeAuth End Session

    App->>Commands: logout(options)
    Commands->>Commands: visible-world admission check
    alt no session
        Commands-->>App: Err(NoSession)
    else accepted
        Commands->>World: queue StartLogoutCommand
    end

    World->>World: deferred pending check
    alt pending operation exists
        World->>App: StdbAuthCommandRejectedMessage
    else no pending operation
        World->>Task: spawn logout task
    end

    alt clear_stored_credentials == true
        Task->>Keyring: clear refresh token best-effort
    else default
        Task->>Keyring: retain refresh token
    end

    alt end_provider_session == true and source is OIDC
        Task->>Provider: open/redirect end-session URL
    else local-only or non-OIDC
        Task->>Task: skip provider logout
    end

    Task-->>World: logout result
    World->>World: clear StdbAuthSession
    World->>World: clear internal credential material
    World->>App: StdbAuthLogoutSucceededMessage or StdbAuthLogoutFailedMessage
```
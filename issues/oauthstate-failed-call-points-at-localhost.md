# OAuthState: a failed `authenticate_client_credentials` or `set_credentials` leaves the state pointing at `http://localhost`, so retries never reach the server

## Summary

`OAuthState::authenticate_client_credentials` and `OAuthState::set_credentials` move the real `AuthorizationManager` out of the state and put a placeholder manager in its place before doing work that can fail. The placeholder is built from `DEFAULT_EXCHANGE_URL = "http://localhost"`. Every `?` on the way returns while the placeholder is still in `self`.

After any error the state is still `Unauthorized`, but its manager now has base URL `http://localhost/`, and the caller's credential store, state store and settings are gone. A retry on the same `OAuthState` runs discovery against `http://localhost/` instead of the MCP server. It never recovers, and if something answers on `localhost:80`, the retry sends the client secret there.

## Where (at c78f276)

- `crates/rmcp/src/transport/auth.rs:4536` `authenticate_client_credentials`: after the swap, `resolve_metadata()`, `validate_client_credentials_metadata()`, `configure_client_credentials()` and `exchange_client_credentials()` all return with `?` without restoring the manager.
- `crates/rmcp/src/transport/auth.rs:4276` `set_credentials`: same pattern with `resolve_metadata()`, `credential_store.save()` and `configure_client_id()`.
- `crates/rmcp/src/transport/auth.rs:265`: `DEFAULT_EXCHANGE_URL = "http://localhost"`.

The wrong-state branches also drop the previous state instead of putting it back:

- `authenticate_client_credentials` called on an `Authorized` state returns an error and discards the authorized manager and its token.
- `complete_authorization` outside `Session` and `to_authorized_http_client` outside `Authorized` do the same.

## Expected behavior

`start_authorization` documents the opposite contract (auth.rs:4337): *"On failure, the state returns to `Unauthorized` so callers can retry without losing the original configuration and stores."*

- It restores the manager on every error path, and so does `request_scope_upgrade`.
- `preregistered_client_recovers_unauthorized_state_after_discovery_failure` and `dcr_recovers_unauthorized_state_after_registration_failure` (#994) test it.
- `authenticate_client_credentials` (#707) and `set_credentials` (#157) never got the same recovery. The client-credentials tests only assert `is_err()` on the first call.

## Reproduction

A mock MCP and authorization server on `127.0.0.1:<port>`, with the same metadata as `tests/test_client_credentials.rs`. Its `/token` answers `503 {"error":"temporarily_unavailable"}` on the first call and a token afterwards:

```rust
let mut state = OAuthState::new(&base_url, None).await?;
let config = || ClientCredentialsConfig::ClientSecret {
    client_id: "m2m-client".into(),
    client_secret: "s3cr3t-value".into(),
    scopes: vec![],
    resource: Some(base_url.clone()),
};
let _ = state.authenticate_client_credentials(config()).await; // Err: transient 503, expected
let _ = state.authenticate_client_credentials(config()).await; // should be Ok
```

Observed:

```
first attempt : ClientCredentialsError("Token exchange failed: Server returned error response: temporarily_unavailable")
attempt 2     : Err(DiscoveryRequestFailed { url: "http://localhost/", .. ConnectionRefused 127.0.0.1:80 })
attempt 3     : Err(DiscoveryRequestFailed { url: "http://localhost/", .. })
/token calls on the real server: 1
```

`set_credentials` behaves the same way:

- The first call while the server is down fails with `DiscoveryRequestFailed` for `http://127.0.0.1:<port>/`, which is correct.
- After the server comes back, the retry fails with `DiscoveryRequestFailed` for `http://localhost/`.

With a small HTTP server on `127.0.0.1:80` that returns 404 for everything except `POST /token`, the retry "succeeds" against that process:

```
retry      : Ok
token held : Ok("token-from-localhost-80")
localhost:80 got: GET /.well-known/oauth-protected-resource
localhost:80 got: GET /.well-known/oauth-authorization-server
localhost:80 got: GET /.well-known/openid-configuration
localhost:80 got: POST /token body="grant_type=client_credentials&client_id=m2m-client&client_secret=s3cr3t-value&resource=http%3A%2F%2F127.0.0.1%3A41949"
```

Discovery finds nothing on `localhost` and falls back to the legacy default endpoints. The client secret is then posted over plain HTTP to `http://localhost/token`, and the resulting `Authorized` state holds a token from the wrong server.

## Impact

- **Any transient failure makes the `OAuthState` unusable.** A 503, a timeout, a server restart or a credential store that fails once is enough. Retry loops, the normal pattern for machine-to-machine clients using client credentials, never recover. The caller has to rebuild the state from scratch, and nothing in the error says so.
- **Where the retry goes depends on the HTTP client.** The reproduction used a loopback base URL with the default client. The rest of this point comes from reading the code and was not reproduced:
  - The placeholder reuses the caller's HTTP client.
  - With the default client, `MetadataAddressResolver` allows loopback only when the original base URL is loopback, so for a public MCP server the retry just fails.
  - A client passed to `OAuthState::new(url, Some(client))` has no address filter (`with_client` sets `address_policy: None`), and neither does one passed to `new_with_oauth_http_client`. With either, the retry goes to whatever listens on `localhost:80` on that machine (a local dev server, a Docker port mapping), with the client secret in the body.

## Suggested direction (for discussion)

- Put the manager back on every error path, as `start_authorization` does, including the wrong-state branches (`*self = old`).
- Or drop the placeholder for these transitions: do the fallible work on the manager in place, and move it into the new variant only after everything has succeeded.
- Add retry-after-failure tests for `authenticate_client_credentials` and `set_credentials`, next to the ones from #994.

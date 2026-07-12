# Supported Providers

The plugin has been tested with the following identity providers. Click a provider name for a detailed setup guide.

## OpenID Connect Providers

| Provider | RBAC | Notes |
|----------|------|-------|
| [Authelia](Provider-Authelia) | Yes | Requires `disablePushedAuthorization: true` |
| [authentik](Provider-Authentik) | Yes | |
| [Keycloak](Provider-Keycloak) | Yes | Supports both realm and client roles |
| [Pocket ID](Provider-Pocket-ID) | Yes | |
| [Kanidm](Provider-Kanidm) | Yes | |
| [Google](Provider-Google) | No | Requires `doNotValidateEndpoints: true`; usernames are numeric |
| [Twitch](Provider-Twitch) | No |  Requires `overrideDefaultScopes: true`; Twitch supports `openid` but not `profile` |

## SAML Providers

| Provider | RBAC | Notes |
|----------|------|-------|
| [Keycloak](Provider-Keycloak) | Yes | Full SAML 2.0 support |

## Adding a Provider Not Listed Here

Any OIDC or SAML 2.0 compliant provider should work. The general requirements are:

**OpenID Connect:**
- `.well-known/openid-configuration` discovery endpoint
- Authorization code flow
- Client ID and secret support
- Configurable redirect URI

**SAML 2.0:**
- Document signing enabled
- Client signature not required
- Configurable ACS URL
- Role attributes in assertions

If you successfully configure a provider not listed here, please [contribute a guide](https://github.com/K0lin/jellyfin-plugin-sso/blob/main/CONTRIBUTING.md) by opening a pull request that updates `providers.md`.

# User Account Linking

Account linking allows a Jellyfin user to connect one or more SSO provider identities to their existing account. This is useful when:

- A user already has a Jellyfin account and wants to add SSO login
- A user wants to link multiple SSO providers to one account
- The Jellyfin username differs from the SSO provider username

## Self-Service Linking Page

Users can manage their own links at:

```
https://<your-jellyfin-domain>/SSOViews/linking
```

To surface this page in the Jellyfin UI after login, add a custom menu link to the Jellyfin Web `config.json` file in the web client root.

The path depends on your installation. For example, the official Docker image uses `/jellyfin/jellyfin-web/config.json`.

```json
{
  "menuLinks": [
    {
      "name": "Manage SSO Accounts",
      "url": "/SSOViews/linking",
      "icon": "link"
    }
  ]
}
```
`menuLinks` adds entries to the main menu after a user is logged in. It does not add buttons to the login page.

### What Users Can Do

- **Link a provider**: click the link button next to a provider name to initiate the SSO flow and link the resulting identity to the current Jellyfin account
- **View linked identities**: see all currently linked SSO accounts
- **Remove a link**: enable delete mode and remove a specific linked identity

## How Linking Works

When a user clicks **Link** for a provider:

1. The browser redirects to the SSO provider's login page
2. After successful authentication, the SSO provider redirects back to Jellyfin
3. The returned identity (e.g., OIDC `sub` claim or SAML NameID) is stored as a canonical link for the user
4. On future logins via that provider, the user is identified by this stored link, regardless of username

## Canonical Links

A canonical link maps a provider-specific identifier (e.g., a UUID `sub` claim) to a specific Jellyfin user ID. This allows:

- Different usernames between Jellyfin and the IdP
- Stable identity even if the IdP username changes
- Multiple IdP accounts linked to one Jellyfin account

## Admin Operations via API

Admins can manage links for any user via the API.

### Link an identity

```
POST /sso/{mode}/Link/{provider}/{jellyfinUserId}
Authorization: MediaBrowser Token="<api-key>"
```

`{mode}` is `oid` or `saml`.

### Remove a link

```
DELETE /sso/{mode}/Link/{provider}/{jellyfinUserId}/{canonicalName}
Authorization: MediaBrowser Token="<api-key>"
```

### List links for a user

```
GET /sso/oid/links/{jellyfinUserId}
GET /sso/saml/links/{jellyfinUserId}
Authorization: MediaBrowser Token="<api-key>"
```

## Removing a User from SSO

To detach a user from SSO and assign them a standard Jellyfin authentication provider:

```
POST /sso/Unregister/{username}
Authorization: MediaBrowser Token="<api-key>"
Content-Type: application/json

"Jellyfin.Server.Implementations.Users.DefaultAuthenticationProvider"
```

After this, the user can only log in with a local Jellyfin password.

## Related Pages

- [OpenID Connect Setup](Configuration-OpenID-Connect)
- [SAML Setup](Configuration-SAML)
- [API Reference](API-Reference)

# Twitch

Twitch supports the OpenID Connect authorization code flow, but it does not
support the standard `profile` scope. Configure the plugin to override its
default scopes for this provider.

## Limitations

- Twitch does not document role claims, so role-based access control is not available.
- The stable Twitch account identifier is the `sub` claim.
- `preferred_username`, `picture`, `email`, and `email_verified` are optional
  claims requested with the OIDC `claims` authorization parameter.
- Requesting `email` or `email_verified` also requires the Twitch
  `user:read:email` scope.

## Twitch Developer Console

1. Create an application in the [Twitch Developer Console](https://dev.twitch.tv/console/apps).
2. Set the OAuth redirect URL to:

   ```
   https://<your-jellyfin-domain>/sso/OID/redirect/twitch
   ```

3. Copy the application's Client ID and Client Secret.

## Jellyfin Plugin Configuration

| Field | Value |
|-------|-------|
| Provider Name | `twitch` |
| OpenID Endpoint | `https://id.twitch.tv/oauth2` |
| Client ID | From the Twitch Developer Console |
| Client Secret | From the Twitch Developer Console |
| Enabled | Enabled |
| Enable Authorization by Plugin | Enabled |
| Enable All Folders | Enabled, or configure libraries manually |
| Roles / Admin Roles | Leave empty |
| Override Default OIDC Scopes | Enabled |
| OIDC Scopes | Leave empty; the plugin still requests `openid` |
| Default Username Claim | `preferred_username` when requested below, otherwise `sub` |

## Request Display Name and Avatar

Set **Additional OIDC Authorization Parameters (JSON)** to:

```json
{
  "claims": {
    "id_token": {
      "preferred_username": null,
      "picture": null
    }
  }
}
```

Set **Default Username Claim** to `preferred_username`. To use the `picture`
claim for avatar provisioning, set **Avatar URL Format** to `@{picture}`.

## Request Email

Add `user:read:email` to **OIDC Scopes**, then request email claims:

```json
{
  "claims": {
    "id_token": {
      "preferred_username": null,
      "picture": null,
      "email": null,
      "email_verified": null
    }
  }
}
```

## Minimal Configuration

If display name, avatar, and email are not needed, leave authorization
parameters empty and set **Default Username Claim** to `sub`.

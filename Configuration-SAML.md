# SAML 2.0 Configuration

SAML configuration is managed via the REST API. The admin UI does not yet support SAML provider setup.

## Prerequisites on Your Identity Provider

- SAML 2.0 support
- Document signing enabled
- Client signature **not** required
- Ability to set a redirect/ACS URI
- Role attributes included in SAML assertions

## ACS (Redirect) URI

Register the following as the Assertion Consumer Service (ACS) URL in your identity provider:

```
https://<your-jellyfin-domain>/sso/SAML/p/<provider-name>
```

## Adding a SAML Provider via API

Send a `POST` request to:

```
POST /sso/SAML/Add/<provider-name>
```

**Headers:**
```
Authorization: MediaBrowser Token="<your-api-key>"
Content-Type: application/json
```

**Request body:**

```json
{
  "samlEndpoint": "https://your-idp.example.com/saml/metadata",
  "samlClientId": "jellyfin",
  "samlCertificate": "<base64-encoded-x509-certificate>",
  "enabled": true,
  "enableAuthorization": true,
  "enableAllFolders": false,
  "enabledFolders": [],
  "adminRoles": ["jellyfin-admins"],
  "roles": ["jellyfin-users"],
  "enableFolderRoles": false,
  "enableLiveTvRoles": false,
  "enableLiveTv": false,
  "enableLiveTvManagement": false,
  "liveTvRoles": [],
  "liveTvManagementRoles": [],
  "folderRoleMapping": []
}
```

## Configuration Fields

| Field | Type | Description |
|-------|------|-------------|
| `samlEndpoint` | string | SAML metadata/binding endpoint URL |
| `samlClientId` | string | Service provider identifier (Entity ID) |
| `samlCertificate` | string | Base64-encoded X.509 certificate for signature validation |
| `enabled` | bool | Activates the provider |
| `enableAuthorization` | bool | Plugin manages user permissions on login |
| `enableAllFolders` | bool | Grants access to all libraries |
| `enabledFolders` | string[] | Library IDs to grant access to |
| `adminRoles` | string[] | SAML roles that grant admin privileges |
| `roles` | string[] | Required SAML roles to allow login (empty = allow all) |
| `enableFolderRoles` | bool | Enables role-to-folder mapping |
| `folderRoleMapping` | array | Array of `{ "role": "...", "folders": ["lib-id"] }` |
| `enableLiveTvRoles` | bool | Enables Live TV RBAC |
| `enableLiveTv` | bool | Live TV access by default |
| `enableLiveTvManagement` | bool | Live TV management by default |
| `liveTvRoles` | string[] | Roles granting Live TV viewing |
| `liveTvManagementRoles` | string[] | Roles granting Live TV management |
| `defaultProvider` | string | Auth provider to assign to new users |
| `schemeOverride` | string | URL scheme override for redirect URI |
| `portOverride` | int | Port override for redirect URI |
| `canonicalLinks` | object | Maps provider IDs to Jellyfin user IDs |

## Getting Your Certificate

Export the X.509 signing certificate from your identity provider. Remove the `-----BEGIN CERTIFICATE-----` and `-----END CERTIFICATE-----` headers and all newlines. The result is the value for `samlCertificate`.

Example using OpenSSL:
```bash
openssl x509 -in idp-cert.pem -outform DER | base64 -w 0
```

## Listing Configured Providers

```
GET /sso/SAML/Get
Authorization: MediaBrowser Token="<your-api-key>"
```

## Deleting a Provider

```
GET /sso/SAML/Del/<provider-name>
Authorization: MediaBrowser Token="<your-api-key>"
```

## Related Pages

- [RBAC](RBAC)
- [API Reference](API-Reference)
- [Security](Security)

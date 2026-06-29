# Quick Start

This guide walks you through the minimum steps to get SSO login working with an OpenID Connect provider.

## Prerequisites

- Plugin installed and Jellyfin restarted (see [Installation](Installation))
- An OIDC-compatible identity provider with:
  - A client ID and client secret
  - A `.well-known/openid-configuration` discovery endpoint
  - Ability to configure a redirect URI

## Step 1: Configure the Redirect URI in your IdP

Add the following URL as an allowed redirect URI in your identity provider:

```
https://<your-jellyfin-domain>/sso/OID/redirect/<provider-name>
```

Replace `<provider-name>` with whatever name you will give the provider (e.g. `authelia`, `keycloak`, `google`).

## Step 2: Add the Provider in Jellyfin

1. Go to **Administration → Plugins → SSO Authentication → Settings**.
2. Scroll to **Provider Identity** and fill in:
   - **Provider Name**: the same name used in the redirect URI
   - **OpenID Endpoint**: base URL exposing `/.well-known/openid-configuration`
   - **Client ID** and **Client Secret**
3. Under **Access Defaults**:
   - Check **Enabled**
   - Check **Enable All Folders** to grant access to all libraries
4. Click **Save**.
5. **Restart Jellyfin**.

## Step 3: Add a Login Page SSO Button

Jellyfin Web does not support adding login-page buttons through `config.json` menu links. `menuLinks` only adds entries to the main menu after a user is already logged in.

To add an SSO button to the login page, use the Jellyfin administration UI:

1. Go to **Administration → General → Branding**.
2. Add the following HTML to **Login disclaimer**, replacing `<provider-name>` and the domain:

```html
<form action="https://<your-jellyfin-domain>/sso/OID/start/<provider-name>">
  <button class="raised block emby-button button-submit">
    Sign in with SSO
  </button>
</form>
```
Users can now click **Sign in with SSO** on the Jellyfin login page.

You can also modify the CSS to make the button look more consistent with the rest of the service.
```css
a.raised.emby-button {
  padding: 0.9em 1em;
  color: inherit !important;
}

.disclaimerContainer {
  display: block;
}
```

At this link, you can see a discussion about the various ways to customize CSS. [Click HERE](https://github.com/9p4/jellyfin-plugin-sso/issues/16)

_If you want to expose the self-service account linking page after login, use menuLinks instead. See [User Account Linking](https://github.com/K0lin/jellyfin-plugin-sso/wiki/User-Account-Linking)_

## Step 4: Test the Login

Open a browser in private/incognito mode and navigate to your Jellyfin instance. Click the SSO link and complete the authentication on your identity provider. You should be redirected back to Jellyfin and logged in automatically.

## Next Steps

- [Configure RBAC (role-based access)](RBAC)
- [Configure account linking](User-Account-Linking)
- [Provider-specific guides](Providers)

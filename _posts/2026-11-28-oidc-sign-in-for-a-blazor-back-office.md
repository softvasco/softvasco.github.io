---
title: "OpenID Connect sign-in for a Blazor back office in .NET 10, and the sign-out that skipped antiforgery"
kicker: "ASP.NET Core / auth"
description: "Cookie session plus OpenID Connect with PKCE for a server-rendered Blazor admin, roles read straight from the token, a fallback policy for everything else, Keycloak in the Aspire AppHost, and why a parameterless minimal API POST didn't check the antiforgery token."
repo: ledger-core
image: /assets/cards/oidc-sign-in-for-a-blazor-back-office.png
---

The [ledger-core](https://github.com/softvasco/ledger-core) back office lists every account and its full history. Until this week anyone who could reach its port could read all of it. It needed sign-in before anything else got added.

I didn't want the admin to know which identity provider sits behind it. Most of the UK .NET contract ads I read this month mention Entra ID, other teams run Keycloak or something else. So the admin speaks plain OpenID Connect, and the only things it reads are an authority URL, a client id and an optional secret.

## Cookie for the session, OIDC for the challenge

The pages render statically on the server (that was the previous decision, ADR 0017), so sign-in happens on ordinary HTTP requests. That keeps it simple: the cookie handler holds the session, and when a page needs a user who isn't there, the OpenID Connect handler redirects to the provider.

```csharp
services.AddAuthentication(options =>
    {
        options.DefaultScheme = CookieAuthenticationDefaults.AuthenticationScheme;
        options.DefaultChallengeScheme = OpenIdConnectDefaults.AuthenticationScheme;
    })
    .AddCookie(options =>
    {
        options.AccessDeniedPath = "/access-denied";
        options.Cookie.Name = "__Host-ledger-admin";
        options.Cookie.SameSite = SameSiteMode.Lax;
        options.Cookie.SecurePolicy = CookieSecurePolicy.Always;
        options.SlidingExpiration = true;
    })
    .AddOpenIdConnect(options =>
    {
        options.Authority = settings.Authority;
        options.ClientId = settings.ClientId;
        options.ClientSecret = settings.ClientSecret;
        options.ResponseType = "code";
        options.UsePkce = true;
        options.SaveTokens = false;
        options.GetClaimsFromUserInfoEndpoint = false;

        // keep the provider's claim names, so "roles" stays "roles" instead of a schema URI
        options.MapInboundClaims = false;
        options.TokenValidationParameters.NameClaimType = "preferred_username";
        options.TokenValidationParameters.RoleClaimType = RolesClaim;
    });
```

Code flow with PKCE, because the admin is a public client in the local setup and PKCE is what stops a stolen code from being exchanged by someone else. `SaveTokens` is off: the admin doesn't call the API with the user's token yet, so there is no reason to carry the tokens around in the cookie. When the API gets its own auth, that changes.

The `__Host-` prefix on the cookie name makes the browser refuse it unless it's Secure, has no Domain and has path `/`. It costs nothing and closes the case where a sibling subdomain sets a cookie with the same name.

One thing I only noticed in the round trip against Keycloak: since .NET 9 the handler uses pushed authorization requests when the provider's metadata says it supports them, and Keycloak does. The parameters go to the provider in a back-channel POST, and the browser redirect only carries a `request_uri`. Nothing to configure, but it means the redirect in a real run doesn't look like the one the tests check.

## Roles straight from the token

`MapInboundClaims = false` is the line that matters most. With the default mapping, a `roles` claim in the ID token gets renamed to the long `http://schemas.microsoft.com/ws/2008/06/identity/claims/role` URI. It still works with `RequireRole` once the role claim type lines up, but every log line, every debug session and every test has to deal with the renamed claims. Turning the mapping off and telling the validation parameters which claim holds the name and which holds the roles keeps the claims exactly as the provider sent them.

Entra ID app roles already arrive as `roles`. In Keycloak, a protocol mapper on the client puts the realm roles into a claim with that name. So both providers end up in the same shape and the admin code doesn't branch.

There are two roles. `ledger-viewer` reads, `ledger-operator` reads and will do the admin actions when they exist. The pages ask for the viewer policy, which either role passes:

```csharp
services.AddAuthorizationBuilder()
    .AddPolicy(BackOfficePolicies.Viewer, policy => policy.RequireRole(BackOfficeRoles.Viewer, BackOfficeRoles.Operator))
    .AddPolicy(BackOfficePolicies.Operator, policy => policy.RequireRole(BackOfficeRoles.Operator))
    .SetFallbackPolicy(new AuthorizationPolicyBuilder().RequireAuthenticatedUser().Build());
```

The fallback policy covers every endpoint that doesn't say anything about authorization, so a page someone adds next month and forgets to mark is closed by default instead of open. The things that must stay anonymous say so: static assets, the health probes, the error page and the not-found page. A signed-in user with neither role gets a 403 and lands on `/access-denied`. The cookie handler's default for that is `/Account/AccessDenied`, a page this app doesn't have, so without the setting they'd see a not found page instead of being told what's missing.

## The sign-out that let anyone through

Sign-out has to be a POST with an antiforgery token. A GET sign-out can be triggered by an image tag on any other site. The form in the nav renders the token:

```razor
<form class="signed-in" method="post" action="sign-out">
    <AntiforgeryToken />
    <span>@context.User.Identity?.Name</span>
    <button type="submit">Sign out</button>
</form>
```

My first version of the endpoint was a minimal API POST with `RequireAntiforgeryTokenAttribute` on it and `app.UseAntiforgery()` in the pipeline. I wrote a test that posts an empty form without the token and expects a 400. It didn't get one: the sign-out went through.

The reason is how the antiforgery middleware decides. Minimal API endpoints only get the check when they bind form data (`[FromForm]`, `IFormFile`, `IFormCollection`). My sign-out binds nothing, so the middleware had nothing to trigger it, and the attribute didn't change that. The fix is to validate it in the handler:

```csharp
// minimal APIs only enforce antiforgery when they bind a form, and this one binds nothing
endpoints.MapPost("/sign-out", async (HttpContext context, IAntiforgery antiforgery) =>
    await antiforgery.IsRequestValidAsync(context)
        ? Results.SignOut(
            new AuthenticationProperties { RedirectUri = "/" },
            [CookieAuthenticationDefaults.AuthenticationScheme, OpenIdConnectDefaults.AuthenticationScheme])
        : Results.BadRequest());
```

Signing out of both schemes clears the cookie and then sends the browser to the provider's end-session endpoint, so the next visit asks for credentials again instead of signing back in with the provider's own session.

Without that test I would have shipped it. The endpoint looked right, it had the attribute, and it worked in the browser because the browser always sent the token.

## Testing without Keycloak, and once with it

The tests can't reach a provider, so they replace the handler's metadata with a static configuration. That's enough to check that an anonymous visitor is redirected with `response_type=code` and `code_challenge_method=S256`, that the health probe answers without sign-in, that a user without a role gets 403, and that the sign-out above rejects a missing token. For the signed-in cases a small test authentication handler hands out a user with whatever roles the test asks for.

That covers the decisions in the admin, but not the round trip. For that the Aspire AppHost runs Keycloak with a realm file: the `ledger-admin` public client and three users, `viewer`, `operator`, and `nobody` with no role. The admin gets only the issuer URL and the client id from the AppHost. I went through it in a Keycloak 26.4 container: viewer and operator reach the pages with their name in the header, nobody lands on the access denied page.

Moving to Entra ID should be configuration: point `Oidc:Authority` at the tenant, register the client and create the two app roles there. I haven't run that one, so I'm not claiming it yet.

The code is in [ledger-core](https://github.com/softvasco/ledger-core), in `src/LedgerCore.Admin/BackOfficeAuthentication.cs` and ADR 0018.

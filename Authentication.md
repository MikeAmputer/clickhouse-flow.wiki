ch-flow has no login of its own. Anyone who can open it can see the table definitions and stats of the configured databases and, if the [sandbox](https://github.com/MikeAmputer/clickhouse-flow/wiki/Sandbox#access) is enabled, use it too.

If other people can reach your instance, put a reverse proxy in front of it that asks for a login. ch-flow itself needs no changes. The examples below are starting points to adapt to your setup.

## Choosing a setup

| Setup | Use it when |
|---|---|
| [Local access only](#local-access-only) | You are the only user, on the machine that runs ch-flow |
| [Basic auth](#basic-auth) | There are a few users, and passwords in a config file are enough |
| [Single sign-on](#single-sign-on) | People should log in with an account they already have, such as Google, GitHub or Microsoft Entra ID |

A private network such as a VPN also works, and needs no proxy: publish the port only on its address.

In every setup, all users who get in can do the same things. ch-flow has no roles and doesn't know who is logged in. To limit what they see, limit the target databases and the rights of the ClickHouse user that ch-flow connects with.

## Local access only

`-p 3000:3000` publishes the port on all network interfaces of the machine. Add `127.0.0.1` to accept only local connections:

```bash
docker run -p 127.0.0.1:3000:3000 \
  -e CHF_DB_URL=http://clickhouse:8123 \
  -e CHF_DB_USERNAME=developer \
  -e CHF_DB_PASSWORD=developer \
  -e CHF_DB_NAME=my_db \
  mikeamputer/ch-flow:latest
```

## Basic auth

The browser asks for a username and a password, and the proxy checks them. This example uses [Caddy](https://caddyserver.com), which also gets and renews the HTTPS certificate.

`docker-compose.yml`:

```yaml
services:
  caddy:
    image: caddy:2
    ports:
      - "80:80"
      - "443:443"
    volumes:
      - ./Caddyfile:/etc/caddy/Caddyfile:ro
      - caddy_data:/data

  ch-flow:
    image: mikeamputer/ch-flow:latest
    environment:
      CHF_DB_URL: "http://clickhouse:8123"
      CHF_DB_USERNAME: "developer"
      CHF_DB_PASSWORD: "developer"
      CHF_DB_NAME: "my_db"

volumes:
  caddy_data:
```

`Caddyfile`:

```
flow.example.com {
	basic_auth {
		alice <password hash>
	}
	reverse_proxy ch-flow:3000
}
```

Add a line for each user. This command asks for a password and prints its hash:

```bash
docker run --rm -it caddy:2 caddy hash-password
```

 - **Don't publish the port of ch-flow.** It has no `ports` in this example, so it can only be reached through the proxy. With a published port, anyone could go around the login.
 - Use HTTPS. Basic auth sends the password with every request, and without HTTPS it can be read on the way.
 - Caddy gets a certificate by itself if the domain is public and points to your server. For an internal name, add `tls internal` to the site block. Browsers then show a warning until they trust Caddy's own certificate authority.

## Single sign-on

[oauth2-proxy](https://oauth2-proxy.github.io/oauth2-proxy/) adds a login with Google, GitHub, Microsoft Entra ID, Keycloak or any other OpenID Connect provider. In this example Caddy handles HTTPS and passes requests to oauth2-proxy, which lets only logged in users through to ch-flow.

Register an OAuth application with your provider first, with `https://flow.example.com/oauth2/callback` as the callback URL. Then add oauth2-proxy to the `docker-compose.yml` from [Basic auth](#basic-auth):

```yaml
  oauth2-proxy:
    image: quay.io/oauth2-proxy/oauth2-proxy:latest
    command:
      - "--provider=google"
      - "--email-domain=example.com"
      - "--client-id=<client id>"
      - "--redirect-url=https://flow.example.com/oauth2/callback"
      - "--upstream=http://ch-flow:3000"
      - "--http-address=0.0.0.0:4180"
    environment:
      OAUTH2_PROXY_CLIENT_SECRET: "<client secret>"
      OAUTH2_PROXY_COOKIE_SECRET: "<cookie secret>"
```

And point the `Caddyfile` to it:

```
flow.example.com {
	reverse_proxy oauth2-proxy:4180
}
```

The cookie secret is a random value that you generate once:

```bash
openssl rand -base64 32 | tr -- '+/' '-_'
```

 - **Limit who can log in.** `--email-domain=example.com` lets in only accounts of that domain. With `--email-domain=*` and no other limit, anyone with a Google account could log in. For GitHub, use `--github-org=<organization>` together with `--email-domain=*`. Other providers are described in the [oauth2-proxy docs](https://oauth2-proxy.github.io/oauth2-proxy/configuration/providers/).
 - As with basic auth, don't publish the port of ch-flow.
 - When a login expires, an open page can no longer load data. Reload it to log in again.

Other ways to get the same result:

 - [Authelia](https://www.authelia.com) or [authentik](https://goauthentik.io), if you have no login provider and want to host one yourself.
 - [Cloudflare Access](https://developers.cloudflare.com/cloudflare-one/access-controls/policies/) or a similar service of your cloud provider, if you don't want to run the login yourself. Make sure that ch-flow can't be reached around it.

## MCP behind a login

[MCP](https://github.com/MikeAmputer/clickhouse-flow/wiki/MCP-Server) clients connect to `/mcp` on the same address, and they usually can't fill in a login page.

**With basic auth**, send the username and password in the header. Leave `CHF_MCP_TOKEN` unset, because ch-flow would expect its own token in the same header.

```bash
claude mcp add --transport http ch-flow https://flow.example.com/mcp --header "Authorization: Basic <credentials>"
```

`<credentials>` is `username:password` in Base64:

```bash
printf '%s' 'alice:password' | base64
```

**With single sign-on**, let `/mcp` skip the login and protect it with a token instead. Set `CHF_MCP_TOKEN`, and [connect the client](https://github.com/MikeAmputer/clickhouse-flow/wiki/MCP-Server#connecting-a-client) with that token as usual. Without the token, the endpoint would be open to everyone.

```
flow.example.com {
	handle /mcp {
		rewrite * /mcp
		reverse_proxy ch-flow:3000
	}
	handle {
		reverse_proxy oauth2-proxy:4180
	}
}
```

> [!WARNING]
> Keep the `rewrite` line. Proxies often treat `/MCP` or `/%6dcp` as the same path as `/mcp`, but ch-flow doesn't, and still answers requests for its data there. Without the line, such a request skips the login and can read your schema. With another proxy, make sure that every request that skips the login is sent to exactly `/mcp`.

## Other proxies

Any reverse proxy works if it does the following. Caddy does both without extra settings.

 - Passes the original `Host` header on. ch-flow refuses requests for data when the host doesn't match the address in the browser.
 - Accepts request bodies of up to 5 MB, which is the limit of ch-flow. The sandbox needs this when you paste many rows.

For example, in nginx:

```nginx
location / {
    auth_basic "ch-flow";
    auth_basic_user_file /etc/nginx/htpasswd;

    proxy_pass http://ch-flow:3000;
    proxy_set_header Host $http_host;
    client_max_body_size 5m;
}
```

## Troubleshooting

| Problem | What to check |
|---|---|
| The page opens, but no data loads, and the logs of ch-flow say `Invalid Server Actions request` | The proxy changes the `Host` header. Pass the original one on. |
| Pasting rows in the sandbox fails with `413` | The proxy limits the size of requests. Raise the limit to 5 MB. |
| An MCP client gets `401` behind basic auth | `CHF_MCP_TOKEN` is set, so ch-flow expects the token in the header that holds the password. Unset it. |
| The browser warns about the certificate | With `tls internal`, the browser has to trust Caddy's certificate authority. For a public domain, check that it points to your server and that ports `80` and `443` are open. |

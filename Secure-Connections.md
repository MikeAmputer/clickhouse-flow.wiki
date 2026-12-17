ch-flow connects to ClickHouse over its HTTP interface, with or without TLS. This page describes each way to connect, and how to set it up.

## Choosing a mode

| Mode | Use it when | URL | Password | `NODE_EXTRA_CA_CERTS` | Client certificate and key |
|---|---|---|---|---|---|
| [HTTP](#http) | The connection doesn't need to be encrypted | `http://` | Optional | — | — |
| [TLS](#tls) | The server certificate is signed by a public CA, as in ClickHouse Cloud | `https://` | Optional | — | — |
| [TLS with a custom CA](#tls-with-a-custom-ca) | The server certificate is self-signed or signed by a private CA | `https://` | Optional | Required | — |
| [mTLS](#mutual-tls-mtls) | The server requires a client certificate, and the user logs in with a password | `https://` | Required | Only for a private CA | Required |
| [mTLS with certificate authentication](#mtls-with-certificate-authentication) | The ClickHouse user is identified by the client certificate | `https://` | Must be empty | Only for a private CA | Required |

Each mode needs only the settings listed for it. Connections in different modes can be used [side by side](#several-connections).

Every example below is shown twice: with [environment variables](https://github.com/MikeAmputer/clickhouse-flow/wiki/Environment-Variables#database-configuration) for a single connection, and as `connectionSettings` of a [config file](https://github.com/MikeAmputer/clickhouse-flow/wiki/Config-File#databaseconfigs) entry.

## HTTP

No TLS settings are needed.

```bash
docker run -p 3000:3000 \
  -e CHF_DB_URL=http://clickhouse:8123 \
  -e CHF_DB_USERNAME=developer \
  -e CHF_DB_PASSWORD=developer \
  -e CHF_DB_NAME=my_db \
  mikeamputer/ch-flow:latest
```

```json
"connectionSettings": {
  "url": "http://clickhouse:8123",
  "username": "developer",
  "password": "developer"
}
```

For a user without a password, leave out `CHF_DB_PASSWORD` or `password`.

## TLS

Use an `https://` URL. The server certificate is verified against the public certificate authorities that Node.js trusts, so there is nothing else to set up.

```bash
docker run -p 3000:3000 \
  -e CHF_DB_URL=https://clickhouse.example.com:8443 \
  -e CHF_DB_USERNAME=developer \
  -e CHF_DB_PASSWORD=developer \
  -e CHF_DB_NAME=my_db \
  mikeamputer/ch-flow:latest
```

```json
"connectionSettings": {
  "url": "https://clickhouse.example.com:8443",
  "username": "developer",
  "password": "developer"
}
```

## TLS with a custom CA

If the server certificate is self-signed or signed by a private CA, provide the CA certificate (for a self-signed server, the server certificate itself) with `NODE_EXTRA_CA_CERTS`. This is a standard Node.js environment variable, so it is set as an environment variable even if the connection is defined in `config.json`.

```bash
docker run -p 3000:3000 \
  -v $(pwd)/certs:/app/certs:ro \
  -e NODE_EXTRA_CA_CERTS=/app/certs/ca.pem \
  -e CHF_DB_URL=https://clickhouse.internal:8443 \
  -e CHF_DB_USERNAME=developer \
  -e CHF_DB_PASSWORD=developer \
  -e CHF_DB_NAME=my_db \
  mikeamputer/ch-flow:latest
```

The connection settings themselves are the same as for TLS:

```json
"connectionSettings": {
  "url": "https://clickhouse.internal:8443",
  "username": "developer",
  "password": "developer"
}
```

- The certificates are trusted in addition to the public ones, and apply to all connections.
- The variable takes a single file in PEM format. To trust several CAs, concatenate their certificates into one file.
- The file is read once on startup. Restart the container after changing it.
- The host name in the URL must be listed in the Subject Alternative Names of the server certificate. Trusting the CA does not skip this check.

## Mutual TLS (mTLS)

The server requires ch-flow to present a certificate to establish the connection. Once connected, ch-flow logs in with the username and password.

Provide the client certificate and its private key, both in PEM format. **A password must be set**, otherwise ch-flow uses [certificate authentication](#mtls-with-certificate-authentication).

```bash
docker run -p 3000:3000 \
  -v $(pwd)/certs:/app/certs:ro \
  -e NODE_EXTRA_CA_CERTS=/app/certs/ca.pem \
  -e CHF_DB_URL=https://clickhouse.internal:8443 \
  -e CHF_DB_USERNAME=developer \
  -e CHF_DB_PASSWORD=developer \
  -e CHF_DB_NAME=my_db \
  -e CHF_DB_TLS_CERT_PATH=/app/certs/client.crt \
  -e CHF_DB_TLS_KEY_PATH=/app/certs/client.key \
  mikeamputer/ch-flow:latest
```

```json
"connectionSettings": {
  "url": "https://clickhouse.internal:8443",
  "username": "developer",
  "password": "developer",
  "tls": {
    "certPath": "/app/certs/client.crt",
    "keyPath": "/app/certs/client.key"
  }
}
```

Leave out `NODE_EXTRA_CA_CERTS` if the *server* certificate is signed by a public CA. It is about trusting the server, and is unrelated to the CA that signed the client certificate.

On the ClickHouse side, client certificates are required by setting `verificationMode` to `strict`, with `caConfig` pointing at the CA that signs them:

```xml
<clickhouse>
  <https_port>8443</https_port>
  <openSSL>
    <server>
      <certificateFile>/etc/clickhouse-server/certs/server.crt</certificateFile>
      <privateKeyFile>/etc/clickhouse-server/certs/server.key</privateKeyFile>
      <caConfig>/etc/clickhouse-server/certs/ca.pem</caConfig>
      <verificationMode>strict</verificationMode>
      <loadDefaultCAFile>false</loadDefaultCAFile>
    </server>
  </openSSL>
</clickhouse>
```

## mTLS with certificate authentication

The client certificate is the login, and no password is used. ch-flow switches to this mode when a client certificate is provided and **the password is empty or not set**.

Create a ClickHouse user that is identified by the Common Name (CN) of the client certificate. For a certificate issued to `CN=ch-flow`:

```sql
CREATE USER ch_flow IDENTIFIED WITH ssl_certificate CN 'ch-flow';
GRANT SELECT ON my_db.* TO ch_flow;
```

Then provide the certificate, the key and the username:

```bash
docker run -p 3000:3000 \
  -v $(pwd)/certs:/app/certs:ro \
  -e NODE_EXTRA_CA_CERTS=/app/certs/ca.pem \
  -e CHF_DB_URL=https://clickhouse.internal:8443 \
  -e CHF_DB_USERNAME=ch_flow \
  -e CHF_DB_NAME=my_db \
  -e CHF_DB_TLS_CERT_PATH=/app/certs/client.crt \
  -e CHF_DB_TLS_KEY_PATH=/app/certs/client.key \
  mikeamputer/ch-flow:latest
```

```json
"connectionSettings": {
  "url": "https://clickhouse.internal:8443",
  "username": "ch_flow",
  "tls": {
    "certPath": "/app/certs/client.crt",
    "keyPath": "/app/certs/client.key"
  }
}
```

The server has to verify client certificates against the CA that signed this one, as in the server configuration shown for [mTLS](#mutual-tls-mtls).

## Several connections

Every entry of `databaseConfigs` has its own connection settings, so modes can be mixed in one config file:

```json
{
  "databaseConfigs": [
    {
      "name": "local",
      "config": {
        "connectionSettings": {
          "url": "http://clickhouse:8123",
          "username": "developer",
          "password": "developer"
        },
        "targetDatabases": ["my_db"]
      }
    },
    {
      "name": "staging",
      "config": {
        "connectionSettings": {
          "url": "https://clickhouse.staging.internal:8443",
          "username": "ch_flow",
          "tls": {
            "certPath": "/app/certs/staging.crt",
            "keyPath": "/app/certs/staging.key"
          }
        },
        "targetDatabases": ["my_db"]
      }
    }
  ]
}
```

```bash
docker run -p 3000:3000 \
  -v $(pwd)/config.json:/app/config/config.json:ro \
  -v $(pwd)/certs:/app/certs:ro \
  -e NODE_EXTRA_CA_CERTS=/app/certs/ca.pem \
  mikeamputer/ch-flow:latest
```

Client certificates are set per connection. `NODE_EXTRA_CA_CERTS` is shared by all of them.

## Certificate files

- Paths are resolved inside the container, so the files have to be mounted into it.
- The files must be readable by the container user, which has UID `1001`. On Linux, private keys are often readable only by their owner.
- Private keys protected by a passphrase are not supported.

## Troubleshooting

When a connection fails, ch-flow shows a short description of the problem. The full error is written to the server log (`docker logs`).

| Message | What to check |
|---|---|
| The database server's TLS certificate is not signed by a trusted authority. | Set `NODE_EXTRA_CA_CERTS` to the CA that signed the server certificate. If it is set, check that the path is correct inside the container and that the file is readable. |
| The database server's TLS certificate does not match its host name. | Use a host name in the URL that is listed in the Subject Alternative Names of the server certificate. |
| The database server's TLS certificate has expired. | Renew the server certificate. |
| The database server's TLS certificate is not valid yet. | Check the validity period of the server certificate, and the clocks of both machines. |
| The database server requires a TLS client certificate. | Provide a client certificate and key for this connection. |
| The database server does not trust the authority of the TLS client certificate. | Check that the client certificate is signed by a CA from `caConfig` in the ClickHouse server configuration. |
| The TLS client certificate has expired. | Renew the client certificate. |
| The TLS client certificate or key file could not be read. | Check both paths, that the files are mounted into the container, and that UID `1001` can read them. |
| The TLS client certificate or key is invalid, or they do not match. | Check that both files are in PEM format, that the key belongs to the certificate, and that the key has no passphrase. |
| The database server rejected the credentials. | With a password, check the username and password. With certificate authentication, check that the user is `IDENTIFIED WITH ssl_certificate` and that its `CN` matches the certificate. If you meant to log in with a password, check that it is set. |

If a connection is missing from the database dropdown altogether, its configuration was skipped. The server log says why, for example when only one of the certificate and key paths is set, or when they are used with an `http://` URL.

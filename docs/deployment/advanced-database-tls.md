# Advanced - Database TLS

By default PlanDev services connect to Postgres the same way they always have. If your database is managed outside the PlanDev stack (for example AWS RDS or Aurora) you can encrypt these connections and verify the server certificate with two environment variables, set on every service that connects to Postgres:

| Variable                   | Description                                                                                          |
| -------------------------- | ---------------------------------------------------------------------------------------------------- |
| `PLANDEV_DB_SSL_MODE`      | `disable`, `require`, `verify-ca` or `verify-full`. Unset by default.                                |
| `PLANDEV_DB_SSL_ROOT_CERT` | Path, inside the container, to a PEM file with one or more CA certificates. Required for `verify-*`. |

The services that read these variables are `plandev_merlin`, `plandev_merlin_worker_*`, `plandev_scheduler`, `plandev_scheduler_worker_*`, `plandev_sequencing`, `plandev_workspace`, `plandev_action` and `plandev_gateway`. Hasura is configured through its database URLs instead (see [Hasura](#hasura) below).

## Modes

| `PLANDEV_DB_SSL_MODE` | Encrypted                   | Certificate chain verified | Host name verified |
| --------------------- | --------------------------- | -------------------------- | ------------------ |
| unset                 | Unchanged default behaviour | Unchanged                  | Unchanged          |
| `disable`             | No                          | No                         | No                 |
| `require`             | Yes                         | No                         | No                 |
| `verify-ca`           | Yes                         | Yes                        | No                 |
| `verify-full`         | Yes                         | Yes                        | Yes                |

Use `verify-full` in production. `verify-ca` is only useful when the host name you connect to cannot appear in the server certificate.

A service refuses to start, rather than connecting with weaker settings, when:

- the mode is not one of the values above (`prefer` and `allow` are not supported because they can fall back to an unencrypted connection);
- a `verify-*` mode is set without `PLANDEV_DB_SSL_ROOT_CERT`;
- the root certificate file does not exist, cannot be read, or does not contain a valid PEM certificate;
- `PLANDEV_DB_SSL_ROOT_CERT` is set while the mode is unset or `disable`.

Empty values are treated as unset. In `require` mode the server certificate is never verified, even if `PLANDEV_DB_SSL_ROOT_CERT` is set. Restart the services after replacing the CA bundle.

## Docker Compose

Put the CA bundle next to your `docker-compose.yml` (for example `./certs/db-ca.pem`), then add the variables and a read-only mount to each PlanDev service:

```yaml
services:
  plandev_merlin:
    environment:
      PLANDEV_DB_HOST: mydb.example.com
      PLANDEV_DB_SSL_MODE: verify-full
      PLANDEV_DB_SSL_ROOT_CERT: /etc/plandev/certs/db-ca.pem
    volumes:
      - ./certs/db-ca.pem:/etc/plandev/certs/db-ca.pem:ro
```

Repeat this for every service listed above. The PlanDev `deployment/docker-compose.yml` contains these lines, commented out, in each service.

## Kubernetes

Store the CA bundle in a ConfigMap (it is public data) or a Secret:

```shell
kubectl create configmap plandev-db-ca --from-file=db-ca.pem
```

Then mount it read-only and set the variables in each deployment:

```yaml
spec:
  template:
    spec:
      containers:
        - name: plandev-merlin
          env:
            - name: PLANDEV_DB_SSL_MODE
              value: verify-full
            - name: PLANDEV_DB_SSL_ROOT_CERT
              value: /etc/plandev/certs/db-ca.pem
          volumeMounts:
            - name: plandev-db-ca
              mountPath: /etc/plandev/certs
              readOnly: true
      volumes:
        - name: plandev-db-ca
          configMap:
            name: plandev-db-ca
```

## Hasura

Hasura does not read `PLANDEV_DB_SSL_MODE`. Add the standard `sslmode` and `sslrootcert` parameters to both `PLANDEV_DATABASE_URL` and `HASURA_GRAPHQL_METADATA_DATABASE_URL`, keep any existing parameters, and mount the same CA bundle into the Hasura container:

```yaml
hasura:
  environment:
    PLANDEV_DATABASE_URL: 'postgres://user:password@mydb.example.com:5432/plandev?options=-c%20search_path%3D...&sslmode=verify-full&sslrootcert=/etc/plandev/certs/db-ca.pem'
    HASURA_GRAPHQL_METADATA_DATABASE_URL: 'postgres://user:password@mydb.example.com:5432/plandev_hasura?sslmode=verify-full&sslrootcert=/etc/plandev/certs/db-ca.pem'
  volumes:
    - ./certs/db-ca.pem:/etc/plandev/certs/db-ca.pem:ro
```

Percent-encode any reserved characters in the user name or password. The [database migration script](/deployment/advanced-database-migrations/) runs through Hasura, so it uses the same settings.

## AWS RDS and Aurora

- Download the RDS CA bundle (`global-bundle.pem`) from the [AWS documentation](https://docs.aws.amazon.com/AmazonRDS/latest/UserGuide/UsingWithRDS.SSL.html) and use it as `PLANDEV_DB_SSL_ROOT_CERT`.
- Use `verify-full` and set `PLANDEV_DB_HOST` to the instance or cluster endpoint, which is the name in the server certificate.
- The `rds.force_ssl` parameter controls whether the server rejects unencrypted connections. It defaults to `1` for RDS for PostgreSQL 15+ and Aurora PostgreSQL 17+, and to `0` for older versions. Change it with a custom (cluster) parameter group. When it is `1`, every PlanDev service must use `require`, `verify-ca` or `verify-full`.

## Checking that connections are encrypted

Run this as a Postgres superuser to list PlanDev connections and whether they use TLS:

```sql
SELECT a.application_name, a.usename, s.ssl, s.version, s.cipher
FROM pg_stat_activity a JOIN pg_stat_ssl s USING (pid)
WHERE a.datname = 'plandev';
```

## Troubleshooting

| Error                                                                                                                 | Likely cause                                                                          |
| --------------------------------------------------------------------------------------------------------------------- | ------------------------------------------------------------------------------------- |
| `The server does not support SSL connections`                                                                         | TLS is disabled on the server but a TLS mode is set.                                  |
| `unable to verify the first certificate`, `self-signed certificate in certificate chain`, `PKIX path building failed` | The root certificate file does not contain the CA that signed the server certificate. |
| `Hostname/IP does not match certificate's altnames`, `The hostname ... could not be verified`                         | `verify-full` with a `PLANDEV_DB_HOST` that is not in the server certificate.         |
| `PLANDEV_DB_SSL_ROOT_CERT ... could not be read` / `does not exist or is not a regular file`                          | The file is not mounted, the path is wrong, or the container user cannot read it.     |
| `Unsupported PLANDEV_DB_SSL_MODE`                                                                                     | Typo, upper case, or an unsupported libpq mode such as `prefer`.                      |

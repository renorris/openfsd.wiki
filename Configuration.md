# Persistent Configuration
Some configuration is persisted in the database. These values are shared between the FSD and webserver processes.

**NOTE:** The most important values to notice here are:
1. `FSD Server Hostname`
2. `API Server Base URL`

Use the frontend web interface (**Configure Server** button) to set these values.

See below:

| Key | Description | Default |
| --- | ----------- | ------- |
| Welcome Message | Message sent to FSD clients upon successful connection | Connected to openfsd |
| FSD Server Hostname | The publicly-accessible hostname clients should use to connect to the FSD server. This value is advertised in the /api/v1/data calls clients use to obtain server info. | localhost |
| FSD Server Ident | Ident name of FSD server. This should be all caps without whitespace | OPENFSD |
| FSD Server Location | Location of the server advertised to clients | Earth |
| API Server Base URL | The publicly-accessible base URL for the API server. This value is used to generate the /api/v1/data fields pointing clients to the correct API server hostname. This value should include the entire HTTPS URI up until the path e.g. `https://api.myfsdserver.com` |

# Environment Variables

## FSD Server

FSD-server-specific environment variables are configured as such:

| Name                        | Description                                            | Default        |
|-----------------------------|--------------------------------------------------------|----------------|
| FSD_LISTEN_ADDRS           | Comma-delimited FSD listen addresses. E.g. `0.0.0.0:6809,0.0.0.0:6810`                                   | :6809          |
| DATABASE_DRIVER            | Golang SQL database driver name. This **must** be either `sqlite` or `postgres`.                        | sqlite         |
| DATABASE_SOURCE_NAME       | Golang SQL database source name. Describes how the database driver should connect to the database. For sqlite, pass in a file name with the correct WAL/busywait pragma options.                         | :memory:       |
| DATABASE_AUTO_MIGRATE      | Whether to automatically run database migrations. NOTE: If this is not set as `true`, the database must be manually migrated with the [golang-migrate](https://github.com/golang-migrate/migrate) tool.       | false          |
| DATABASE_MAX_CONNS         | Maximum number of database connections. For small servers, leaving this at 1 is fine.                 | 1              |
| NUM_METAR_WORKERS          | Number of METAR fetch workers to run.                  | 4              |
| SERVICE_HTTP_LISTEN_ADDR   | Internal HTTP service listen address                            | :13618         |
| CONNECTION_TIMEOUT_SECONDS | Seconds after which FSD connections will be closed for inactivity. WARNING: setting this any lower than 30 seconds can break your server. | 30 |

## Web Server

Webserver-specific environment variables are configured as such:

| Name                        | Description                                            | Default        |
|-----------------------------|--------------------------------------------------------|----------------|
| LISTEN_ADDR           | HTTP listen address. E.g. `0.0.0.0:8000          | :8000          |
| DATABASE_DRIVER            | Golang SQL database driver name. This **must** be either `sqlite` or `postgres`.                        | sqlite         |
| DATABASE_SOURCE_NAME       | Golang SQL database source name. Describes how the database driver should connect to the database. For sqlite, pass in a file name with the correct WAL/busywait pragma options.                         | :memory:       |
| DATABASE_MAX_CONNS         | Maximum number of database connections. For small servers, leaving this at 1 is fine.                 | 1              |
| FSD_HTTP_SERVICE_ADDRESS   | Internal HTTP service listen address. This **must** be properly set to point to the running FSD server's internal HTTP API.                            |         |

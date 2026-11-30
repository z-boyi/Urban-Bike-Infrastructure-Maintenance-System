# Application

Node.js + Express app for the Urban Bike Infrastructure Maintenance System.

Setup and run instructions (UBC Oracle or local Docker) are in the [main README](../README.md#running-it).

Quick reference for `Application/.env`:

| Key | UBC Oracle | Local Docker |
|---|---|---|
| `ORACLE_USER` | `ora_YOUR-CWL` | `system` |
| `ORACLE_PASS` | `aYOUR-STUDENT-NUMBER` | your container password |
| `ORACLE_HOST` | `dbhost.students.cs.ubc.ca` (rewritten to `localhost` by `db-tunnel`) | `localhost` |
| `ORACLE_PORT` | `1522` (rewritten by `db-tunnel`) | `1521` |
| `ORACLE_DBNAME` | `stu` | `FREEPDB1` |
| `PORT` | `65535` | `65535` |
| `ORACLE_CLIENT_LIB` | set by `local-start` / `remote-start.sh` (Thick mode) | leave unset (Thin mode) |

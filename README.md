# Urban Bike Infrastructure Maintenance System

A web app for managing a city bike-share fleet: bikes, stations, reported issues and the maintenance tasks assigned to technicians. Built by Group 80 for **UBC CPSC 304 (Relational Databases), 2025W Term 2**.

**Stack:** Oracle Database · Node.js + Express · `node-oracledb` · vanilla HTML/CSS/JavaScript

---

## Team

| Member | Main areas |
|---|---|
| **Boyi Zhang** | Bike and station module (queries, API routes, UI), schema constraints, local / Docker setup |
| **Xinghao Huang** | Maintenance task and technician module, schema fixes, merging and page layout |
| **Runtan Zhang** | Initial table definitions, issue module (insert, delete, projection, HAVING) |

---

## Features

The UI has three views, switched from the top of the page.

**Bikes and stations**
- Add, list and delete stations (deleting a station that still has bikes is refused)
- Add, list and delete bikes (deleting a bike also removes its issue records and component links)
- Update a bike's status
- Search bikes by any combination of status, brand and postal code
- Count bikes per station

**Issues**
- Report an issue for a bike (creates a matching `IssueRule` with result `Pending` if it is new; both inserts run in one transaction)
- List and delete issue records
- Choose which issue columns to display (projection)
- List bikes with their number of issue records

**Maintenance**
- Create, list and delete maintenance tasks
- Reassign a task to another technician, or mark it complete (records end time and duration)
- List a technician's tasks
- Technicians whose task count is above the average
- Technicians assigned to every task (relational division)

---

## Database

`Application/scripts/sql/db.sql` drops and recreates **20 tables** and loads **116 sample rows** (at least 5 per table). It can be run repeatedly.

| Area | Tables |
|---|---|
| Bikes and stations | `Bike`, `RegularBike`, `EBike`, `BikeStation`, `StationInfo`, `StationAddress`, `Component`, `ConsistOf` |
| Issues | `IssueRecord`, `IssueRule`, `Report` |
| Maintenance | `Maintenance`, `MaintenanceTask`, `Need` |
| Staff | `Staff`, `Technician`, `Inspector`, `Manager` |
| Customers | `CustomerAccount`, `CustomerContact` |

Design notes:
- **ISA hierarchies** as one table per subclass: `RegularBike` / `EBike` under `Bike`, and `Technician` / `Inspector` / `Manager` under `Staff`. Subclass keys are foreign keys with `ON DELETE CASCADE`.
- **Normalization:** `(ConditionScore, Description) → Result` is split out of `IssueRecord` into `IssueRule`; customer contact details are split from accounts by email.
- **Constraints:** `CHECK` on battery level (0–100), condition score (0–10), stock and price (≥ 0), and `CHECK (ManagerID IS NULL OR ManagerID <> StaffID)` so no one manages themselves.
- **Weak entity:** `MaintenanceTask` has key `(TaskID, MaintenanceID)` and is deleted with its `Maintenance`.

### Required queries and where they live

| Query type | Feature | Endpoint |
|---|---|---|
| Insert | Add bike / station / issue / task | `POST /bike/insert`, `/station/insert`, `/issue/insert`, `/maintenance-task/insert` |
| Update | Bike status; reassign or complete a task | `POST /bike/update-status`, `/maintenance-task/update` |
| Delete | Bike, station, issue, task | `POST /bike/delete`, `/station/delete`, `/issue/delete`, `/maintenance-task/delete` |
| Selection | Search bikes by optional filters | `GET /bike/search` |
| Projection | Pick issue columns to show | `POST /issue/projection` |
| Join | Tasks for a technician (4 tables) | `GET /technician/tasks?TechnicianID=` |
| Aggregation with GROUP BY | Bikes per station | `GET /bike/count-per-station` |
| Aggregation with HAVING | Bikes with issue records | `GET /issue/bike-many-issues` |
| Nested aggregation | Technicians above average workload | `GET /technician/above-average-workload` |
| Division | Technicians on every task | `GET /technician/working-on-all-tasks` |

There are 23 routes in total, including list endpoints for each table and `GET /check-db-connection`.

---

## Architecture

```
public/index.html + scripts.js   →   appController.js   →   appService.js   →   Oracle
(fetch, renders tables)              (Express routes)        (SQL, connection pool)
```

- Every query uses **bind variables**. The projection query builds its column list only from a fixed whitelist, since column names cannot be bound.
- All database access goes through `withOracleDB()`, which takes a connection from the pool and always returns it in `finally`.
- Oracle error codes are translated into readable messages (duplicate key, missing field, foreign key, child records exist, value too long, bad date).

```
Application/
├── server.js               Express entry point, serves public/
├── appController.js        Routes
├── appService.js           SQL and database logic
├── utils/envUtil.js        Reads .env
├── public/                 index.html, scripts.js, styles.css
├── scripts/sql/db.sql      Schema and sample data
├── scripts/mac, scripts/win  SSH tunnels and Instant Client setup
└── remote-start.sh         Start script for the UBC undergrad servers
Project Deliverables/       Milestone 1–4 PDFs
```

---

## Running it

Requires **Node.js 18+**. Install dependencies once:

```bash
cd Application
npm install
```

The app reads `Application/.env` (not committed). Pick one of the two databases below.

### Option A: UBC Oracle (course setup)

Needs a UBC CS undergrad account and [Oracle Instant Client](https://www.oracle.com/database/technologies/instant-client/downloads.html). The UBC server needs Thick mode, which the app turns on when `ORACLE_CLIENT_LIB` is set.

1. Create `Application/.env`:

   ```env
   ORACLE_USER=ora_YOUR-CWL
   ORACLE_PASS=aYOUR-STUDENT-NUMBER
   ORACLE_HOST=dbhost.students.cs.ubc.ca
   ORACLE_PORT=1522
   ORACLE_DBNAME=stu
   PORT=65535
   ```

2. **Run on your own computer** (through an SSH tunnel):
   1. Run the Instant Client setup once. It asks for the Instant Client folder and writes `local-start.sh` / `local-start.cmd`, which sets `ORACLE_CLIENT_LIB` for you.
      - macOS: `sh scripts/mac/instantclient-setup.sh`
      - Windows: `scripts\win\instantclient-setup.cmd`
   2. In a separate terminal, open the database tunnel and leave it running. It rewrites `ORACLE_HOST` / `ORACLE_PORT` in `.env` to the local tunnel.
      - macOS: `sh scripts/mac/db-tunnel.sh`
      - Windows: `scripts\win\db-tunnel.cmd`
   3. Start the app with `sh local-start.sh` (or `local-start.cmd`) and open `http://localhost:65535`.

3. **Or run on the UBC undergrad server:** copy the project there, set `TEAM_NUMBER` in `remote-start.sh`, run `./remote-start.sh`, then on your own computer run `scripts/mac/server-tunnel.sh` (or the Windows version) and open the URL it prints.

4. Load the schema and data by running `scripts/sql/db.sql` in SQL\*Plus on the undergrad server (`sqlplus ora_YOUR-CWL@stu`, then `@db.sql`) or in any SQL client connected through the tunnel.

See the [CPSC 304 Node setup guide](https://www.students.cs.ubc.ca/~cs-304/resources/javascript-oracle-resources/node-setup.html) for more detail.

### Option B: Local Oracle in Docker

No Instant Client needed: leave `ORACLE_CLIENT_LIB` unset and the driver uses Thin mode.

```bash
docker run -d --name oracle-free -p 1521:1521 -e ORACLE_PASSWORD=Oracle123 gvenzl/oracle-free
```

```env
ORACLE_USER=system
ORACLE_PASS=Oracle123
ORACLE_HOST=localhost
ORACLE_PORT=1521
ORACLE_DBNAME=FREEPDB1
PORT=65535
```

Run `scripts/sql/db.sql` against the container (for example with the Oracle SQL Developer extension for VS Code), then:

```bash
node server.js
```

Open `http://localhost:65535`.

---

## Known limitations

- No authentication or roles; any visitor can call every endpoint, including deletes.
- Reassigning and completing a task are committed separately rather than in one transaction.
- Some failed operations still return HTTP 200 with `success: false`.
- `Bike.Status` is free text (no `CHECK` list).
- `BikeStation` and `StationAddress` overlap; `Bike` references `BikeStation`.

## Course deliverables

Milestone reports (proposal and ER diagram, relational schema and normalization, check-in, implementation) are in [`Project Deliverables/`](Project%20Deliverables/).

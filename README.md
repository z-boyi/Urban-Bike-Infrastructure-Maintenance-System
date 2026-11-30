# Urban Bike Infrastructure Maintenance System

A web app for running maintenance on a city bike-share fleet. It tracks bikes and stations, issues reported by inspectors, and the maintenance tasks assigned to technicians.

Group 80 project for **UBC CPSC 304 (Relational Databases), 2025W Term 2**.

**Stack:** Oracle Database · Node.js + Express · `node-oracledb` 5.2 · HTML / CSS / vanilla JavaScript

---

## Team

| Member | Main areas |
|---|---|
| **Boyi Zhang** | Bike and station module: queries, API routes and UI for insert / list / delete / update / search / count; `Staff` self-reference constraint; drop-table section of `db.sql` |
| **Xinghao Huang** | Maintenance task and technician module (join, nested aggregation, division); schema fixes and sample data; merging individual work; page layout |
| **Runtan Zhang** | Initial table definitions; issue module (insert, delete, projection, HAVING) |

---

## Features

The page has three views: **Bikes**, **Issues** and **Maintenance**.

**Bikes and stations**
- Add, list and delete stations. Deleting a station that still has bikes is refused with a clear message.
- Add, list and delete bikes. Deleting a bike also removes its subtype row, issue records and component links.
- Update a bike's status.
- Search bikes by any combination of status, brand and postal code.
- Count bikes at each station.

**Issues**
- Report an issue for a bike. If the (condition score, description) pair is new, an `IssueRule` with result `Pending` is created first; both inserts commit together.
- List and delete issue records.
- Choose which issue columns to display.
- List bikes with their number of issue records.

**Maintenance**
- Create, list and delete maintenance tasks.
- Reassign a task to another technician, or mark it complete (sets end time and duration).
- List the tasks of one technician.
- Find technicians whose task count is above the average.
- Find technicians assigned to every task.

---

## Database

`Application/scripts/sql/db.sql` drops and recreates **20 tables** and inserts sample data (at least 5 rows per table). It is safe to run again.

| Area | Tables |
|---|---|
| Bikes and stations | `Bike`, `RegularBike`, `EBike`, `BikeStation`, `StationInfo`, `StationAddress`, `Component`, `ConsistOf` |
| Issues | `IssueRecord`, `IssueRule`, `Report` |
| Maintenance | `Maintenance`, `MaintenanceTask`, `Need` |
| Staff | `Staff`, `Technician`, `Inspector`, `Manager` |
| Customers | `CustomerAccount`, `CustomerContact` |

Design choices:
- **ISA hierarchies, one table per subclass.** `RegularBike` / `EBike` under `Bike`; `Technician` / `Inspector` / `Manager` under `Staff`. Each subclass key is also a foreign key to the parent with `ON DELETE CASCADE`.
- **Normalization.** `(ConditionScore, Description) → Result` does not depend on `IssueID`, so it lives in `IssueRule` and `IssueRecord` references it with a composite foreign key. Customer contact details are split from accounts by email.
- **Constraints.** `CHECK` on battery level (0–100), condition score (0–10), stock and price (≥ 0). `Staff.ManagerID` references `Staff` and has `CHECK (ManagerID IS NULL OR ManagerID <> StaffID)`, so a manager has no manager and nobody manages themselves.
- **Weak entity.** `MaintenanceTask` is keyed by `(TaskID, MaintenanceID)` and deleted with its `Maintenance`.
- **Deliberate delete behaviour.** Issue records belong to a bike and are cascaded. Bikes are not cascaded from a station, so a station with bikes cannot be deleted by accident.

The ER diagram, relational schema and normalization steps are in the milestone reports under [`Project Deliverables/`](Project%20Deliverables/).

---

## Queries and endpoints

| Query type | What it does | Endpoint |
|---|---|---|
| Insert | Add a station, bike, issue or task | `POST /station/insert`, `/bike/insert`, `/issue/insert`, `/maintenance-task/insert` |
| Update | Change a bike's status; reassign or complete a task | `POST /bike/update-status`, `/maintenance-task/update` |
| Delete | Remove a station, bike, issue or task | `POST /station/delete`, `/bike/delete`, `/issue/delete`, `/maintenance-task/delete` |
| Selection | Search bikes with optional filters | `GET /bike/search?status=&brand=&postalCode=` |
| Projection | Show only the chosen issue columns | `POST /issue/projection` |
| Join | Tasks of one technician (`Technician`, `Staff`, `MaintenanceTask`, `Maintenance`) | `GET /technician/tasks?TechnicianID=` |
| Aggregation with GROUP BY | Bikes per station | `GET /bike/count-per-station` |
| Aggregation with HAVING | Bikes with issue records | `GET /issue/bike-many-issues` |
| Nested aggregation | Technicians above the average task count | `GET /technician/above-average-workload` |
| Division | Technicians on every task (`NOT EXISTS … MINUS …`) | `GET /technician/working-on-all-tasks` |

There are 23 routes in total, including list endpoints for each table and `GET /check-db-connection`.

---

## How it works

```
public/index.html + scripts.js  ──fetch──▶  appController.js  ──▶  appService.js  ──▶  Oracle
   forms and result tables                  Express routes         SQL + connection pool
```

- **Bind variables everywhere.** User input is never concatenated into SQL. The bike search builds `WHERE 1=1 AND …` from fixed fragments and binds each value.
- **Column whitelist for projection.** Column names cannot be bound, so the requested names are looked up in a fixed map and anything else is dropped.
- **One connection wrapper.** `withOracleDB()` takes a connection from the pool and always returns it in `finally`.
- **Readable errors.** Oracle error codes are translated for the user: duplicate key (ORA-00001), missing value (01400), unknown parent (02291), child rows exist (02292), value too long (12899), bad date (01840 / 01861).
- **Safe rendering.** Results are written into tables with `textContent`, not `innerHTML`.

### Project layout

```
Application/
├── server.js               Express entry point; serves public/
├── appController.js        Routes
├── appService.js           SQL and database access
├── utils/envUtil.js        Reads .env
├── public/                 index.html, scripts.js, styles.css
├── scripts/sql/db.sql      Schema and sample data
├── scripts/mac, scripts/win  SSH tunnels and Instant Client setup
├── remote-start.sh         Start script for the UBC undergrad servers
└── draft/                  Each member's work before merging (suffix _BZ, _RZ, _XH)
Project Deliverables/       Milestone 1–4 reports
```

---

## Running it

You need a UBC CS undergrad account (the app uses the course Oracle server), Node.js, and [Oracle Instant Client](https://www.oracle.com/database/technologies/instant-client/downloads.html) when running on your own computer.

> **Apple Silicon Macs:** `oracledb` 5.2 ships only an x64 macOS binary. Use an x64 build of Node under Rosetta, or run the app on the undergrad server (option 2).

### 1. Configure

Create `Application/.env`:

```env
ORACLE_USER=ora_YOUR-CWL
ORACLE_PASS=aYOUR-STUDENT-NUMBER
ORACLE_HOST=dbhost.students.cs.ubc.ca
ORACLE_PORT=1522
ORACLE_DBNAME=stu
PORT=65535
```

Then install dependencies:

```bash
cd Application
npm install
```

### 2. Load the database

On the undergrad server (`ssh YOUR-CWL@remote.students.cs.ubc.ca`), from the folder containing `db.sql`:

```bash
sqlplus ora_YOUR-CWL@stu
SQL> @db.sql
```

### 3a. Run on your own computer

1. One-time setup. Enter your Instant Client folder when asked; this creates `local-start.sh` (or `local-start.cmd`).
   - macOS: `sh scripts/mac/instantclient-setup.sh`
   - Windows: `scripts\win\instantclient-setup.cmd`
2. In a second terminal, open the database tunnel and keep it running. It points `ORACLE_HOST` / `ORACLE_PORT` in `.env` at the tunnel.
   - macOS: `sh scripts/mac/db-tunnel.sh`
   - Windows: `scripts\win\db-tunnel.cmd`
3. Start the app with `sh local-start.sh` (or `local-start.cmd`) and open `http://localhost:65535`.

### 3b. Run on the undergrad server

1. Copy the project to the server and run `npm install` there if needed.
2. Make sure `TEAM_NUMBER` is set in `remote-start.sh`, then run `./remote-start.sh`. It picks a free port and starts the app.
3. On your own computer, run `sh scripts/mac/server-tunnel.sh` (or `scripts\win\server-tunnel.cmd`), enter that port, and open the URL it prints.

More detail: [CPSC 304 Node setup guide](https://www.students.cs.ubc.ca/~cs-304/resources/javascript-oracle-resources/node-setup.html).

---

## Known limitations

- No login or roles. Anyone who can reach the server can call every endpoint, including deletes.
- Reassigning and completing a task are committed in separate statements, not one transaction.
- Updating a bike's status checks first and then updates, so two simultaneous requests can both pass the check.
- Some failures return HTTP 200 with `success: false` instead of a 4xx status.
- `Bike.Status` is free text with no `CHECK` list.
- `BikeStation` and `StationAddress` hold the same columns; `Bike` references `BikeStation`.
- Depends on the UBC Oracle server, so it cannot run without a UBC account.

# ClinicBook team project: Rodaiana and Kamal

This document changes the [final project guide](README.md) for one team of two. Everything in that guide still applies (the ClinicBook option, section 3 "What every project must have", the milestones, the rubric, the demo and the defense), **except** what is written here.

The goal: one shared repository, and **each of you does every kind of work** (entities and migrations, business rules, API, validation, security, every level of test, CI, Docker, docs). At the defense, each of you is asked about your own code **and** your partner's.

- [1. What changes from the solo rules](#1-what-changes-from-the-solo-rules)
- [2. How the work is split](#2-how-the-work-is-split)
- [3. Contracts you agree on day 3](#3-contracts-you-agree-on-day-3)
- [4. Task list](#4-task-list)
- [5. Coverage matrix](#5-coverage-matrix)
- [6. Day-by-day plan](#6-day-by-day-plan)
- [7. Git workflow](#7-git-workflow)
- [8. How you are graded](#8-how-you-are-graded)
- [9. Demo and defense as a pair](#9-demo-and-defense-as-a-pair)

## 1. What changes from the solo rules

| Solo rule (guide section 1) | For this team |
| --- | --- |
| One person, one repository. Work alone. | Two people, **one repository**: `clinicbook`. You may help each other, but every task has one owner, and that owner writes the code. |
| Commit every day. | **Each of you** commits on at least 8 of the 10 days. We check with `git log --author`. |
| You must be able to explain every line. | You must explain every line **you** wrote, and the main flow of your partner's slice (section 9). |
| Choose a project. | ClinicBook, exactly as in guide section 2, all five business rules. |

## 2. How the work is split

The split is **by feature (vertical)**, not by layer. If one of you did "security" and the other "tests", each would miss half of the rubric. Instead, each of you owns one slice of the app from the migration to the integration test, and the cross-cutting work (security, CI, Docker, docs) is cut in two halves, one for each.

| | Kamal: **Slice A, doctors and schedule** | Rodaiana: **Slice B, appointments** |
| --- | --- | --- |
| Entities | `User`, `Doctor`, `WorkingHours` | `Appointment`, `AppointmentStatus` |
| Endpoints | Admin adds doctors and sets working hours. Everyone lists doctors and free slots. A doctor sees their schedule and marks `DONE` / `NO_SHOW` with a note. | A patient books, lists, reads and cancels their own appointments. The admin lists all appointments. |
| Business rules | Rule 1: a slot is 30 minutes, inside working hours, in the future (400). Doctor ownership: a doctor marks only their own appointments (404). | Rule 2: double booking is 409, with a unique index. Rule 3: at most 3 future appointments. Rule 4: cancel up to 2 hours before. Rule 5: another patient's appointment is 404. |
| Security half | Register, login, BCrypt, JWT, `SecurityConfig` with role rules, 401 and 403 as `ProblemDetail`. | `CurrentUser` (who is calling, read from the JWT), ownership checks in the service layer. |
| Errors half | Validation on every DTO in slice A. | The one `GlobalExceptionHandler` and the exception classes everyone uses. |
| Infra half | CI workflow, JaCoCo 70% gate, Actuator health, Swagger with the bearer token. | Two-stage `Dockerfile` (non-root), `compose.yaml` with the app and health checks, `.env.example`. |
| Docs half | `README.md`, seed data with the demo accounts. | `requests.http` that runs the whole demo, `docs/PLAN.md` business rules section. |
| Cross task (in the partner's slice) | X1: unit tests for the cancel rule, and a test that the admin list has no N+1. | X2: `@WebMvcTest` for register and login, and unit tests for the free-slots calculation. |
| Bonus (optional) | Redis cache for the doctor list and free slots, with a test that booking evicts it. | RabbitMQ events `appointment.booked` and `appointment.cancelled`, a consumer that stores notifications, a dead-letter queue. |

The cross tasks are there so that each of you has written and read real code in the other slice before the defense.

## 3. Contracts you agree on day 3

The slices meet in four places. Agree on these first, in a 30-minute call on day 3 morning, and write them in `docs/PLAN.md`. Then nobody waits for anybody.

| Contract | Owner | Used by | Shape (a starting point, change it together) |
| --- | --- | --- | --- |
| The JWT claims | Kamal (K7) | Rodaiana (R6) | `sub` = user id, `email`, `roles` = `["PATIENT"]`. For a doctor, also `doctorId`. |
| `CurrentUser` | Rodaiana (R6) | Kamal (K6) | `long userId()`, `boolean hasRole(Role)`, `Optional<Long> doctorId()` |
| `SlotPolicy` | Kamal (K5) | Rodaiana (R3) | `void check(Doctor doctor, LocalDateTime start)`, which throws `InvalidSlotException`, so the API returns 400 |
| `AppointmentRepository` queries | Rodaiana (R2) | Kamal (K4, K6) | `List<LocalDateTime> findActiveStartTimes(long doctorId, LocalDateTime from, LocalDateTime to)` and `Page<Appointment> findByDoctorIdAndStartTimeBetween(...)` |
| Exceptions | Rodaiana (R1) | both | `NotFoundException` (404), `ConflictException` (409), `InvalidSlotException` and `BusinessRuleException` (400) |

Until the real one is merged, write against the interface and use a Mockito mock in your tests.

**Flyway version numbers are reserved**, so two branches never both write a `V3`:

| Version | Owner | Content |
| --- | --- | --- |
| `V1__users.sql` | Kamal | `users` (email unique, password hash, role) |
| `V2__doctors.sql` | Kamal | `doctors`, `working_hours` |
| `V3__appointments.sql` | Rodaiana | `appointments`, the unique index, the indexes for the lists |
| `V4__seed.sql` | Kamal | demo admin, 2 doctors with hours, 2 patients, a few appointments |
| `V5` and up | whoever needs one | write the number in your issue **before** you start, and tell your partner |

## 4. Task list

Each task is one GitHub issue in the `clinicbook` repository, with its owner, its milestone and the label `slice-a`, `slice-b` or `shared`. Close it from the pull request (`Closes #12`).

### Shared (both of you, together)

| ID | Task | Milestone |
| --- | --- | --- |
| S1 | Draw the ER diagram together, agree on the package layout and the branch rules. Kamal writes the doctors and auth part of `docs/PLAN.md`, Rodaiana the appointments part and the business rules. | M1 |
| S2 | The day 3 contracts call (section 3), written in `docs/PLAN.md`. | M2 |
| S3 | A fresh-clone check: one of you clones into a new folder and runs the README on the other's laptop. Fix what breaks. Tag `v1.0.0`. | M3 |
| S4 | Rehearse the demo twice with a timer (section 9). | Demo |

### Kamal: slice A, doctors and schedule

| ID | Task | Done when | Milestone |
| --- | --- | --- | --- |
| K1 | **CI and coverage.** Make CI upload the test and JaCoCo reports. Add the JaCoCo `check` goal with 70% line coverage (copy it from `files/session-14/system/task-api/pom.xml`). | A PR that drops coverage goes red. | M2 |
| K2 | **Users and doctors data.** `V1` and `V2` migrations, the `User`, `Doctor` and `WorkingHours` entities, their repositories. | `ddl-auto: validate` starts clean on an empty database. | M2 |
| K3 | **Doctor endpoints.** `POST /api/admin/doctors`, `PUT /api/admin/doctors/{id}/working-hours`, `GET /api/doctors?specialty=` (paged), `GET /api/doctors/{id}`. DTOs with Bean Validation. 201 with `Location`. | Swagger shows them, wrong input is 400. | M2 |
| K4 | **Free slots.** `GET /api/doctors/{id}/slots?date=2026-12-10`: the 30-minute slots inside the working hours, minus the booked ones (from `findActiveStartTimes`), minus the past. | Unit tests: a day with no hours, a fully booked day, today after noon. | M2 |
| K5 | **Rule 1: `SlotPolicy`.** On the 30-minute grid, inside the working hours, in the future, else 400. Use an injected `Clock`, never `LocalDateTime.now()`. | Unit tests for each reason, plus the edges (exactly at closing time, one minute ago). | M2 |
| K6 | **The doctor's schedule.** `GET /api/doctors/me/appointments?date=`, `PATCH /api/appointments/{id}/outcome` with `DONE` or `NO_SHOW` and a note. Another doctor's appointment is 404. Only a `BOOKED` appointment that has started can be marked, else 409. | Unit tests for 404 and 409. | M3 |
| K7 | **Security, part A.** `POST /api/auth/register` (always a `PATIENT`), `POST /api/auth/login`, BCrypt, JWT with the claims from section 3, the secret from `JWT_SECRET`. `SecurityConfig` with the role rules. 401 and 403 answered as `ProblemDetail`. | No password hash in any response or log. | M3 |
| K8 | **Slice A tests.** `@WebMvcTest` on the doctor controller: 401 without a token, 403 for a patient on an admin endpoint. `@DataJpaTest` on Testcontainers PostgreSQL: the specialty search with paging. `AuthIT`: register, log in, call `/api/doctors` with the token. | All green in `mvn verify`. | M3 |
| K9 | **Seed, Swagger and README.** `V4__seed.sql` with the demo accounts (BCrypt hashes, password `secret123`). Swagger with the "Authorize" button for the bearer token. Actuator `health`. `README.md` from the guide template, with the CI badge. | The README's "Run it" works on a fresh clone. | M3 |
| X1 | **Cross task in slice B.** Unit tests for the cancel rule (2 hours before, exactly 2 hours, after the start). A test that counts the SQL statements of `GET /api/admin/appointments` and fails if there is an N+1. | Rodaiana reviews and merges it. | M3 |
| KB | *Bonus:* Redis cache for `GET /api/doctors` and the free slots. Booking or cancelling evicts the slots of that doctor and day, and a test proves it. | | Bonus |

### Rodaiana: slice B, appointments

| ID | Task | Done when | Milestone |
| --- | --- | --- | --- |
| R1 | **Errors for everyone.** `GlobalExceptionHandler` with `@RestControllerAdvice` that returns `ProblemDetail`: 400 with the list of field errors, 404, 409, and a safe 500 with no stack trace. The exception classes from section 3. **Do it first, on day 3.** | A unit or slice test for each status. | M2 |
| R2 | **Appointments data.** `V3` migration: the `appointments` table, a **partial unique index** on `(doctor_id, start_time)` for the rows that are not `CANCELLED` (so a cancelled slot can be booked again), indexes for the patient and the admin lists. The `Appointment` entity and its repository, with the queries from section 3. | Starts with `validate`. | M2 |
| R3 | **Booking, rules 2 and 3.** `POST /api/appointments` with `doctorId` and `startTime`, which returns 201 with `Location`. It calls `SlotPolicy` (400). Same doctor and time: 409, checked in Java **and** caught from the unique index (`DataIntegrityViolationException`). A fourth future appointment: 409. | Unit tests for each rule with Mockito and a fixed `Clock`. | M2 |
| R4 | **Patient endpoints, rule 4.** `GET /api/appointments/me` (paged, newest first), `GET /api/appointments/{id}`, `POST /api/appointments/{id}/cancel` (204). Cancelling less than 2 hours before the start, or after it: 409. | Unit tests. | M2 |
| R5 | **Admin list.** `GET /api/admin/appointments?doctorId=&date=&status=` (paged), loading the doctor and the patient in the same query (fetch join or `@EntityGraph`). | One query per page, seen in the SQL log. | M3 |
| R6 | **Security, part B, rule 5.** `CurrentUser` from the JWT. Ownership in `AppointmentService`: a patient reads, lists and cancels only their own appointments, and someone else's is 404. The role rules for slice B endpoints in `SecurityConfig`. | Unit tests for the 404. | M3 |
| R7 | **Slice B tests.** `@WebMvcTest` on the appointment controller: 401, 403 (a doctor trying to book), 400 for a bad body. `@DataJpaTest` on Testcontainers PostgreSQL: the unique index stops a double booking, and a cancelled slot can be booked again. `BookingIT`: patient 1 logs in and books, patient 2 gets 409 on the same slot and 404 on patient 1's appointment. | All green in `mvn verify`. | M3 |
| R8 | **Docker.** A two-stage `Dockerfile` that runs as a non-root user, with a `HEALTHCHECK` on Actuator. `compose.yaml` with `postgres` and the app, health checks, `depends_on` with `service_healthy`, secrets from `.env`. Add a CI step that builds the image. | `docker compose up -d --build --wait` on a fresh clone. | M3 |
| R9 | **Demo script.** `requests.http` (or a Postman collection) that runs the whole demo from top to bottom: log in as each role, the happy path, then every error from guide section 7. | Runs without editing, on the seed data. | M3 |
| X2 | **Cross task in slice A.** `@WebMvcTest` on the auth controller: 400 for a bad email, 409 for an email that exists, 401 for a wrong password. Unit tests for the free-slots calculation (K4). | Kamal reviews and merges it. | M3 |
| RB | *Bonus:* `appointment.booked` and `appointment.cancelled` events to RabbitMQ after the commit, a consumer that stores notifications, a dead-letter queue, and a test. | | Bonus |

Count: 11 tasks each (9 in your own slice, 1 cross task, 1 bonus), plus the 4 shared ones.

## 5. Coverage matrix

Each row is something from guide section 3 or the rubric. **No cell is empty**: each of you does every kind of work.

| Area (rubric points) | Kamal | Rodaiana |
| --- | --- | --- |
| Entities and Flyway migrations (5, 8 pts) | K2, K9 seed | R2 |
| Indexes and no N+1 (5) | K3 specialty search | R5, plus X1 by Kamal |
| REST design, 201 + `Location`, paging (2, 12 pts) | K3, K6 | R3, R4, R5 |
| Business rules in the service (3, 15 pts) | K5 rule 1, K6 doctor ownership | R3 rules 2 and 3, R4 rule 4, R6 rule 5 |
| Database constraint backing a rule (3) | `users.email` unique | partial unique index, R2 |
| Bean Validation on DTOs (4, 8 pts) | K3, K7 | R3 |
| `ProblemDetail` errors (4) | K7 (401 and 403) | R1 (400, 404, 409, 500) |
| Register, login, BCrypt, JWT (6, 15 pts) | K7 | uses them in R6, tests them in X2 |
| Roles and ownership (6) | K7 role rules, K6 doctor ownership | R6 patient ownership |
| Unit tests with Mockito (7, 15 pts) | K4, K5, K6 | R1, R3, R4, R6 |
| `@WebMvcTest` with 401 / 403 (7) | K8 | R7, X2 |
| `@DataJpaTest` on Testcontainers (7) | K8 | R7 |
| `*IT` with a real token (7) | K8 `AuthIT` | R7 `BookingIT` |
| CI (8, 5 pts) | K1 workflow and coverage gate | R8 image build step |
| Docker (9, 5 pts) | K9 Actuator health | R8 Dockerfile and Compose |
| Docs and Swagger (3) | K9 README, Swagger | R9 `requests.http`, PLAN business rules |
| Code quality and Git (10, 7 pts) | own PRs, reviews of Rodaiana's PRs | own PRs, reviews of Kamal's PRs |
| Bonus | KB Redis cache | RB RabbitMQ events |

## 6. Day-by-day plan

Day 1 is the first working day after Session 14. Same milestones as the guide: **M1** day 2, **M2** day 5, **M3** day 9, demo day 10.

| Day | Kamal | Rodaiana |
| --- | --- | --- |
| 1 | Together: clone the repo, run it, read this document and the issues. S1: the ER diagram and the rules. | (together) |
| 2 | Doctors and auth part of `PLAN.md`. Start K2. **M1** | Appointments part and business rules of `PLAN.md`. **M1** |
| 3 | S2 contracts call (morning). K2, then K5 | S2 contracts call (morning). R1 first, then R2 |
| 4 | K3, K4 | R3 |
| 5 | K1. Fix what the reviews find. **M2** | R4. Fix what the reviews find. **M2** |
| 6 | K7. Code review call with the instructor (book it, together) | R6 on top of K7's branch (or a mock `CurrentUser`), R5 |
| 7 | K6, X1 | R7 slice tests, X2 |
| 8 | K8 | R7 `BookingIT`, R8 |
| 9 | K9. S3 fresh-clone check, tag `v1.0.0`. **M3** | R9. S3 fresh-clone check. **M3** |
| 10 | S4 rehearse twice. Demo and defense | S4 rehearse twice. Demo and defense |

Bonus tasks only after your M3 tasks are merged.

## 7. Git workflow

1. **`main` is protected.** Nobody pushes to it. Every change goes through a pull request.
2. **One branch per issue**, named after it: `k/K3-doctor-endpoints`, `r/R3-booking`. Small PRs: one issue, at most about 400 changed lines.
3. **Your partner reviews and merges your PR.** You never merge your own. The reviewer runs it, leaves at least one real comment or question, and only approves code they could explain at the defense.
4. **CI must be green** before merge.
5. **Pull `main` every morning** and rebase or merge it into your branch, so conflicts stay small.
6. **Daily commits for each of you**, with clear messages. When you pair on something, the one who did not type adds `Co-authored-by: Name <email>` to the commit.
7. **Never commit `.env`** or a real secret. `.env.example` has names only.

## 8. How you are graded

- **The project score** comes from the rubric in guide section 5, the same for both of you, because you ship one system.
- **Your contribution** is checked per row of the coverage matrix, from `git log --author`, your merged PRs and your closed issues. If one of you has no merged work in a row, **your** points for that rubric area are halved. The other person keeps theirs.
- **Your defense** can lower any area for you alone, as in the guide: an area you cannot explain loses up to half of its points.
- **Reviews count** under "Code quality and Git": a PR approved with no comment and no run does not count as a review.
- **Late milestones** cost both of you, as in the guide.

## 9. Demo and defense as a pair

**The demo (10 minutes)**: each of you presents half, and you swap the keyboard.

| Minute | Who | Show |
| --- | --- | --- |
| 0 to 2 | Kamal | What ClinicBook is, the roles, the ER diagram, one design decision. |
| 2 to 4 | Kamal | Log in as admin, add a doctor with hours. Log in as a patient, list the free slots. |
| 4 to 6 | Rodaiana | Book, list, cancel. Then break the rules: double booking 409, fourth appointment 409, late cancel 409, someone else's appointment 404. |
| 6 to 7 | Kamal | 401 without a token, 403 with the wrong role, 400 for a bad slot. The doctor marks an appointment `DONE`. |
| 7 to 9 | Rodaiana | The green CI run, the coverage number, one test each of you is proud of. |
| 9 to 10 | Rodaiana | `docker compose ps`, and what you would do next. |

**The defense (15 minutes for the pair)**: the questions from guide section 8, asked to one of you by name, with the repo open. Each of you gets:

- at least two questions about **your own** slice, and
- at least two questions about **your partner's** slice. For example, Kamal explains the partial unique index and `BookingIT`, and Rodaiana explains how the JWT is checked and how `SlotPolicy` decides on a 400.

Your partner may not answer for you. The reviews and the cross tasks are how you prepare for this.

# FixTogether

Residents in the same apartment building can share one technician visit for similar repairs. The coordinator proposes a visit, and each resident reviews their own appointment and share of the call-out fee. The technician sees the visit after every resident accepts.

## Run locally

From this folder, run:

```bash
bash ./run.sh
```

Open [FixTogether](http://127.0.0.1:8080) in your browser. Press **Ctrl+C** in the terminal to stop the stack.

The launcher uses Java 21 or newer, Maven, MySQL Server and its client, NGINX, OpenSSL, and curl. It works with these tools on the macOS PATH. The first build downloads dependencies from Maven Central. The launcher creates its own MySQL data directory, credentials, and logs in `.runtime/`. Your data stays there between runs. The site, internal services, and database listen on loopback.

## Try the demo

1. Sign in as **Asha** and submit a plumbing request for apartment 203. Sign out and create similar requests as **Dev** and **Ira** for apartments 302 and 408.
2. Sign in as **Coordinator**, select the three requests, and propose a future visit with Ravi Kumar, 30 minutes per apartment, and a ₹600 call-out fee.
3. Sign in as each resident, review their slot and ₹200 fee share, and choose **Accept slot and fee**.
4. Sign in as **Technician**. Ravi’s schedule shows one confirmed visit with three consecutive apartment slots.

The buttons on the sign-in page fill in the demo credentials. All demo accounts use `FixTogether123!`. A second technician, `tech2@fix.test`, is available to demonstrate assignment isolation.

## Architecture

| Component | Responsibility |
| --- | --- |
| NGINX | Serves the browser dashboard and routes API calls to the Spring Boot services |
| Identity service | Authenticates demo accounts with BCrypt and issues one-hour signed JWTs |
| Repairs service | Stores requests and returns only the caller’s own requests to residents |
| Bookings service | Checks request matches and technician assignments over HTTP, proposes slots, splits fees in paise, and records acceptances |
| MySQL | Gives each service its own schema and login. Transactions prevent duplicate bookings and overlapping technician visits |

Each service validates the JWT and applies Spring Security role checks. Residents can accept only their own slot. Technicians see only their own confirmed visits. Fee shares are for display and review. The demo uses seeded accounts and records no payments.

By default NGINX uses port 8080, MySQL uses 13306, and the Spring services use 18081–18083. To use a different web or database port, set `FIX_WEB_PORT` or `FIX_DB_PORT` when running the launcher.

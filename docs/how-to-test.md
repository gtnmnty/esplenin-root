# How to test the running app

Notes for the person or agent who tries a feature by hand. No passwords here.

## Start

- Start Postgres, Redis and Mailpit in `hotel-reservation/` with `docker compose up -d`, then the app with `./mvnw spring-boot:run`. Use your own database for a test that changes settings.
- Swagger UI needs the profile `-Pswagger-ui`.

## Sign in over HTTP

- `GET /api/v1/auth/csrf`, then `POST /api/v1/auth/sign-in`. Send the cookie `__Host-XSRF-TOKEN` back in the header `X-XSRF-TOKEN`.
- The cookies are `Secure`. Over plain http a client has to keep them by hand.
- One IP gets 5 sign-ins in 15 minutes, for all accounts together. Sign in once for each role and keep the session. The count is in the memory of the app: a restart clears it, emptying Redis does not.
- Test staff are inserted with SQL, or invited and set through the emailed link.

## Bookings

- Check-in is at most 5 days ahead by default. A branch can set up to 60 (`max_advance_booking_days`). Not every branch offers pay after check-out.
- Charges need a guest who is checked in: assign a room, verify the ID, check in.
- The database refuses a new timezone for a branch with bookings, and new dates for a booking without its nights.
- Guest emails can take a few minutes to reach Mailpit after many bookings.
- Raising `room_type_inventory.total_rooms` by hand makes the inventory job log "Oversold". That is the test data, not a bug.

## Stripe

- With a dummy key, recording or sending a failed card refund again answers 503. Use test keys, or a local stand-in for `api.stripe.com`.
- A webhook event needs the `api_version` that the app expects, and a signature made with the webhook secret.
- The refund job has a lock. When the app is killed during a Stripe call, the refund goes out again after about 5 minutes, with the same key.
- A change of a booking with an open payment asks Stripe first. A stand-in needs GET and cancel of `/v1/payment_intents/{id}`, or the change answers 503.

## The frontend

- Against your own backend: `BACKEND_API_URL=http://localhost:<port> pnpm exec next dev -p <port>`. Set `APP_FRONTEND_URL` and `APP_CORS_ALLOWED_ORIGINS` of the backend to that frontend. Staff sign in at `/staff/login`.
- The mocked specs need no backend. Build once, run `pnpm start` on port 3000, and the set runs with `--workers=3`.
- Put no second copy of the frontend under the folder that `next dev` runs in: it crashed on that.

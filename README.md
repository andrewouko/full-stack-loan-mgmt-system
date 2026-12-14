# Loan management system

See loans, their repayments, and which ones are on time, late or in default. Flask and GraphQL behind, React in front.

## The rules

| Paid | Status |
|---|---|
| Up to 5 days after the due date | On time |
| 6 to 30 days after | Late |
| More than 30 days after | Defaulted |
| Not yet | Unpaid |

The status is worked out when you ask for it, from the two dates. It's never stored, so it can't go stale.

## Run it

```bash
cp server/.env.example server/.env
(cd server && docker compose up --build)    # http://localhost:2024
cd web && npm install && npm run dev            # http://localhost:5173
```

Backend tests: `cd server && pip install -r requirements.txt && pytest`

## Worth a look

- **Types from end to end:** the GraphQL schema is written in typed Python (Strawberry), and the React types are generated from it. Change a field and the frontend stops compiling.
- **Swappable storage:** the business rules only know about a small data store interface. Today it's in memory.
- **Paging:** lists use a cursor and a limit instead of page numbers.

## Known limits

- Data is in memory, so restarting the server resets it. PostgreSQL is the next step.
- No sign-in, and no frontend tests yet.

More detail: [server](server/README.md) and [web](web/README.md)

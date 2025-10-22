API Contracts and Integration Notes

- Auth
  - POST /api/auth/login
    - request: { "username": "...", "password": "..." }
    - response: { "token": "...", "expires_in": 3600 }

- Users
  - GET /api/users
    - query: ?page=&limit=
    - response: { "data": [...], "meta": { "total": 0 } }

- Example frontend-backend contract
  - Frontend expects backend to expose an /api/health endpoint returning status and build info:
    - GET /api/health -> { "status": "ok", "version": "x.y.z" }

Add more endpoints here as implementation stabilizes.

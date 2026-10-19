This is the general diagram for the API. Some routes are documented, some are not and require more research. I underestimated how hard it would be to create an API, more so hard as in I haven't created an API from scratch, more so modified an already created API.

<img width="898" height="1316" alt="Screenshot 2026-10-05 184520" src="https://github.com/user-attachments/assets/094f85a3-42b8-4713-9dd8-b71465e4fe0e" />

* POST /api/v1/scans
* GET /api/v1/endpoints
* GET /api/v1/scans/{scanId}/changes
* GET /api/v1/alerts
* GET /api/v1/alerts/{alertId}
* PATCH /api/v1/alerts/{alertId}
* POST /api/v1/auth/login

These are roughly the official routes to be used using the /api/v1 routes. This includes scanning an uploaded DB that the client sends, displaying recent scans on client dashboard, comparing new scan to previous scan to detect changes, a list of alerts depending on severity of changes, details of said alert saying generally what changed and recommended options, and how the user chooses to mark the alert, whether it is resolved or open, as well as a route for user login on the dashboard.


This is the general diagram for the API. Some routes are documented, some are not and require more research. I underestimated how hard it would be to create an API, more so hard as in I haven't created an API from scratch, more so modified an already created API.

<img width="898" height="1316" alt="Screenshot 2026-10-05 184520" src="https://github.com/user-attachments/assets/094f85a3-42b8-4713-9dd8-b71465e4fe0e" />

<html>
<body>
<!--StartFragment-->
POST | /api/v1/scans | Client | Upload the SQLite DB. Server authenticates, validates, stores, runs the comparison, and creates alerts
-- | -- | -- | --
GET | /api/v1/endpoints | Dashboard | List monitored devices with last scan time and open alert count
GET | /api/v1/scans/{scanId}/changes | Dashboard | Added, removed, and modified files for a scan
GET | /api/v1/alerts | Dashboard | List alerts, with optional filters like ?status=open
GET | /api/v1/alerts/{alertId} | Dashboard | Alert details: file path, old hash, new hash, time
PATCH | /api/v1/alerts/{alertId} | Dashboard | Acknowledge, resolve, or mark as false positive
POST | /api/v1/auth/login | Dashboard | Log in so only authorized users see alerts

<!--EndFragment-->
</body>
</html>

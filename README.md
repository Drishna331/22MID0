# URL Shortener Microservice
**Register Number:** 22MID0XXX

## Setup
```bash
npm install
node server.js
```

## Test Outputs

### POST /shorten
```bash
curl -X POST http://localhost:3000/shorten \
  -H "Content-Type: application/json" \
  -d '{"url": "https://www.google.com"}'
```
**Output:**
```json
{"original_url":"https://www.google.com","short_url":"xjylE6","created_at":"2026-05-15T17:13:46.908Z"}
```

### GET /stats/:shortcode
```bash
curl http://localhost:3000/stats/xjylE6
```
**Output:**
```json
{"original_url":"https://www.google.com","short_url":"xjylE6","clicks":1,"created_at":"2026-05-15T17:13:46.908Z"}
```

### Duplicate URL Detection (Bonus)
**Output:**
```json
{"original_url":"https://www.google.com","short_url":"xjylE6","note":"URL already shortened. Returning existing entry."}
```

### Invalid URL Error Handling
**Output:**
```json
{"error":"Invalid URL. Must be a valid http or https URL."}
```

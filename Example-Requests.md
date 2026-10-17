# Example Requests

## Introduction

This page contains representative API request and response examples used throughout the Quality Inspection System.

The examples are simplified for documentation purposes and focus on illustrating how business documents flow through the application.

---

# Retrieve Inspection Card

## Request

```http
GET /api/cards/1001
```

## Example Response

```json
{
  "cardId": 1001,
  "workOrder": "WO-10001",
  "status": "OPEN",
  "inspector": "INSPECTOR",
  "measurements": [
    {
      "measurementId": 1,
      "name": "Pressure",
      "value": 120
    }
  ],
  "checklist": [
    {
      "checkId": 1,
      "description": "Visual Inspection",
      "result": "PASS"
    }
  ]
}
```

---

# List Inspection Cards

## Request

```http
GET /api/cards
```

## Example Response

```json
[
  {
    "cardId": 1001,
    "status": "OPEN"
  },
  {
    "cardId": 1002,
    "status": "CLOSED"
  }
]
```

---

# Update Inspection Card

## Request

```http
PUT /api/cards/1001
```

```json
{
  "status": "IN_PROGRESS"
}
```

## Example Response

```json
{
  "message": "Inspection card updated successfully"
}
```

---

# Close Inspection Card

## Request

```http
POST /api/cards/1001/close
```

## Example Response

```json
{
  "cardId": 1001,
  "status": "CLOSED"
}
```

---

# Retrieve Measurements

## Request

```http
GET /api/cards/1001/measurements
```

## Example Response

```json
[
  {
    "measurementId": 1,
    "name": "Pressure",
    "value": 120
  }
]
```

---

# Retrieve Findings

## Request

```http
GET /api/cards/1001/findings
```

## Example Response

```json
[
  {
    "findingId": 1,
    "severity": "MEDIUM",
    "description": "Cosmetic defect"
  }
]
```

---

# Explain Inspection Card (AI)

## Request

```http
POST /api/ai/explain-card
```

```json
{
  "cardId": 1001
}
```

## Example Response

```json
{
  "summary": "The inspection card represents a completed quality inspection with all mandatory checks successfully passed."
}
```

---

# Generate Work Order Report (AI)

## Request

```http
POST /api/ai/work-order-report
```

```json
{
  "workOrder": "WO-10001"
}
```

## Example Response

```json
{
  "report": "Work order inspection summary generated successfully."
}
```

---

# Manufacturing Statistics (AI)

## Request

```http
POST /api/ai/statistics
```

```json
{
  "period": "monthly"
}
```

## Example Response

```json
{
  "totalInspections": 150,
  "passed": 140,
  "failed": 10,
  "passRate": 93.3
}
```

---

# Error Example

## Request

```http
GET /api/cards/99999
```

## Example Response

```json
{
  "error": "Inspection card not found"
}
```

---

# Concurrency Conflict Example

## Request

```http
PUT /api/cards/1001
```

## Example Response

```json
{
  "error": "Resource has been modified by another user"
}
```

HTTP Status:

```text
412 Precondition Failed
```

---

# API Design Philosophy

The API follows several principles:

- Business-oriented endpoints
- JSON document exchange
- Optimistic locking
- Consistent error handling
- AI integration
- Minimal transformation logic

The API works naturally with JSON Duality Views and document-centric business entities.

---

## Related Pages

- [[API Overview]]
- [[Web Client]]
- [[Explain Inspection Card]]
- [[Work Order Report]]
- [[Manufacturing Statistics]]
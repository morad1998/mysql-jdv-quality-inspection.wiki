# API Overview

## Introduction

The Quality Inspection System exposes its functionality through a REST-based API.

The API serves as the primary integration layer between:

- Web Client
- AI Features
- Database
- External Consumers

The API was intentionally designed to work with business documents rather than isolated database tables.

---

## Architecture Role

```text
Web Client
     |
     v
 REST API
     |
     v
JSON Duality Views
     |
     v
Relational Database
```

The API acts as the bridge between users and the underlying data model.

---

## Design Objectives

The API was designed to provide:

- Simple business-oriented endpoints
- JSON document exchange
- Optimistic concurrency control
- Consistent error handling
- AI integration points
- Clear separation of responsibilities

---

## Core Resources

### Inspection Cards

Primary business entity of the system.

Capabilities include:

- List cards
- Retrieve card details
- Update inspection information
- Close inspections

---

### Measurements

Inspection measurements associated with a card.

Examples:

- Pressure
- Temperature
- Weight
- Voltage

---

### Checklist Items

Inspection checkpoints used during quality verification.

Examples:

- Visual inspection
- Documentation verification
- Safety validation

---

### Findings

Quality observations discovered during inspection.

Examples:

- Missing component
- Cosmetic defect
- Assembly issue

---

### Attachments

Supporting evidence associated with inspections.

Examples:

- Photographs
- Reports
- Supporting documents

---

## Request Format

Requests use JSON payloads.

Example:

```json
{
  "status": "OPEN",
  "workOrder": "WO-10001"
}
```

---

## Response Format

Responses return structured JSON documents.

Example:

```json
{
  "cardId": 1001,
  "workOrder": "WO-10001",
  "status": "OPEN"
}
```

---

## Concurrency Control

The API supports optimistic locking.

Purpose:

Prevent accidental overwriting of changes when multiple users edit the same inspection card simultaneously.

Benefits:

- Improved data consistency
- Better user experience
- Reduced update conflicts

---

## Error Handling

The API returns meaningful HTTP status codes.

Examples:

| Status | Meaning |
|----------|----------|
| 200 | Success |
| 201 | Resource Created |
| 400 | Invalid Request |
| 401 | Unauthorized |
| 404 | Resource Not Found |
| 409 | Conflict |
| 412 | Concurrency Conflict |
| 500 | Internal Error |

---

## AI Integration Endpoints

The API provides dedicated endpoints for AI-assisted analysis.

Examples:

### Explain Inspection Card

Generate a business explanation for an inspection.

### Work Order Report

Generate summarized work-order analysis.

### Manufacturing Statistics

Produce statistical insights from inspection data.

---

## Security Principles

The API follows several security principles:

- Least privilege
- Input validation
- Controlled AI access
- Read-only AI operations
- Database-enforced integrity

---

## Benefits

The API design allows:

- Web application integration
- AI integration
- Future mobile applications
- Future third-party integrations
- Simplified document-centric workflows

---

## Related Pages

- [[Example Requests]]
- [[Web Client]]
- [[Explain Inspection Card]]
- [[Work Order Report]]
- [[Manufacturing Statistics]]
# AI Data Boundary

## Introduction

The project includes AI-assisted capabilities designed to operate on approved business documents rather than direct access to the entire database.

The objective is to provide useful business insights while maintaining security, governance, and data integrity.

---

## Design Principles

The AI architecture follows several principles:

- Read-only access
- No direct data modification
- No arbitrary SQL generation
- Controlled document access
- Business-focused responses

---

## Why an AI Boundary?

Allowing AI systems unrestricted database access introduces risk.

Examples include:

- Accessing unrelated data
- Generating unsafe queries
- Producing inconsistent results
- Violating security principles

Instead, the AI receives approved business documents.

---

## Architecture

```text
Relational Tables
        |
        v
JSON Duality Views
        |
        v
Read-Only AI Boundary
        |
        v
AI Service
        |
        v
Business Response
```

---

## Approved Data Sources

The AI operates on business documents derived from:

- Inspection Cards
- Measurements
- Checklist Results
- Findings
- Attachments Metadata

The AI does not directly interact with application tables.

---

## Read-Only Operation

The AI layer cannot:

- Insert records
- Update records
- Delete records
- Execute arbitrary SQL

All generated responses are informational only.

---

## Benefits

### Security

Reduces exposure of database objects.

### Predictability

Ensures AI operates on approved business data.

### Governance

Creates a clear separation between operational data and AI processing.

### Simplicity

Allows AI prompts to work with meaningful business documents.

---

## Supported AI Scenarios

### Inspection Explanation

Explain the content of an inspection card in business language.

### Work Order Reporting

Generate a summarized report for a work order.

### Manufacturing Statistics

Analyze historical inspection information and report trends.

---

## Design Outcome

The AI boundary demonstrates how modern AI capabilities can be integrated into enterprise applications while maintaining strong governance and database control.

---

## Related Pages

- [[JSON Duality Views]]
- [[Explain Inspection Card]]
- [[Work Order Report]]
- [[Manufacturing Statistics]]
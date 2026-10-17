# Project Overview

## Introduction

The MySQL JSON Duality Views Quality Inspection System is a demonstration application designed to explore how document-centric application development can be achieved while preserving the strengths of a relational database.

The application models a manufacturing quality inspection process where inspectors perform inspections, record measurements, complete checklists, register findings, and attach evidence.

The project was created as an Oracle ACE contribution to evaluate and demonstrate MySQL JSON Duality Views in a realistic business scenario.

---

## Business Problem

Quality inspection systems typically require developers to maintain two different representations of data:

1. Relational tables for storage
2. JSON documents for APIs and applications

This often creates:

- Complex joins
- Complex object mapping
- Data transformation overhead
- Increased maintenance effort

MySQL JSON Duality Views provide an alternative approach by exposing relational data as editable JSON documents.

---

## Project Goals

The project was designed to evaluate:

- JSON Duality Views
- Document-centric application development
- REST API simplification
- AI-ready data structures
- Real-world manufacturing use cases

---

## Core Features

### Inspection Cards

Store and manage quality inspection records.

### Measurements

Capture inspection measurements and tolerance values.

### Checklists

Record pass/fail inspection checkpoints.

### Findings

Track quality issues and observations.

### Attachments

Associate evidence files with inspection cards.

### REST API

Provide programmatic access to inspection data.

### AI Features

Generate:

- Inspection summaries
- Work order reports
- Manufacturing statistics

---

## Technology Areas Evaluated

- MySQL JSON Duality Views
- Relational + Document Hybrid Modeling
- REST API Design
- AI-Assisted Manufacturing Analytics

---

## Repository

Source code:

https://github.com/morad1998/mysql-jdv-quality-inspection

---

## Related Pages

- [[Architecture Overview]]
- [[Data Model]]
- [[JSON Duality Views]]
- [[AI Data Boundary]]
- [[API Overview]]
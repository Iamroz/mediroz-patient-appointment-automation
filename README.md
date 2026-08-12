# Mediroz Patient Appointment Automation

A clinic-focused n8n automation project for patient appointment intake, scheduling, confirmation, and appointment reminders.

## Workflow

### 1. Patient appointment intake

Patient requests are captured through an n8n form, stored in PostgreSQL, added to Google Calendar, and followed by a Gmail confirmation.

### 2. Appointment reminder

A scheduled workflow checks confirmed appointments whose reminder has not been sent, retrieves the patient contact record, sends the reminder through Gmail, and then updates `reminder_sent = true`.

## Technology Stack

- n8n — workflow orchestration
- PostgreSQL — patient and appointment data
- Google Calendar — appointment scheduling
- Gmail — confirmation and reminders

## Workflow Screenshots

### Patient Appointment Automation

![Patient Appointment Workflow](docs/screenshots/patient-appointment-workflow.jpg)

### Appointment Reminder Automation

![Appointment Reminder Workflow](docs/screenshots/appointment-reminder-workflow.jpg)

## Planned Phase 2

- WhatsApp notifications
- No-show tracking and analytics
- Clinic operations dashboard
- Audit trail / activity logging
- Vendor management
- Notification delivery monitoring

## Security

This repository must not contain real patient records, credentials, API keys, OAuth tokens, database passwords, or other protected health information.

For production clinic deployment, add appropriate authentication, access controls, encryption, backups, retention policies, audit logging, and applicable healthcare/privacy controls.

## Repository Structure

```text
mediroz-patient-appointment-automation/
├── README.md
└── docs/
    └── screenshots/
        ├── patient-appointment-workflow.jpg
        └── appointment-reminder-workflow.jpg
```

## Status

**Phase 1 — Core appointment automation documented**

# Delivery Management System - Salesforce Automation

A Salesforce-based delivery management solution that automates the detection of potentially fraudulent or problematic deliveries using location validation and risk scoring.

---

## 🎯 Overview

This solution addresses two critical business challenges in delivery operations:

1. **Missed Delivery Location Validation** - Detects when drivers mark deliveries as "non-delivered" while being far from the actual delivery address
2. **Non-Deliverable Risk Scoring** - Flags consignments that are likely to fail delivery based on historical patterns

Both use cases work together to reduce delivery fraud, improve operational efficiency, and enable proactive intervention before delivery issues occur.

---

## 📦 Use Cases

### Use Case 1: Missed Delivery Location Validation

#### Problem Statement
Drivers sometimes mark deliveries as "missed" or "non-delivered" without actually attempting delivery at the correct location. This results in:
- Customer complaints
- Redelivery costs
- Revenue loss
- Fraudulent non-delivery claims

#### Solution
When a **Missed Delivery Case** is created in Salesforce:
1. A Record-Triggered Flow automatically invokes the `MissedDeliveryLocationValidator` class
2. The system retrieves the driver's GPS coordinates from the Tracking Event
3. The receiver's address is geocoded using the Positionstack API
4. Haversine distance is calculated between driver location and receiver location
5. If distance exceeds **500 meters**, the Case is flagged as a **Location Mismatch**
6. An HTML email alert is sent to the Case Owner with full details and a direct link to the Case

#### Key Features
- ✅ Async processing using `@future(callout=true)` to avoid Flow callout restrictions
- ✅ Automatic geocoding of receiver addresses
- ✅ Haversine formula for accurate distance calculation
- ✅ Professional HTML email notifications
- ✅ Detailed mismatch notes saved to Case record
- ✅ Error handling with Case stamping for visibility

---

### Use Case 2: Non-Deliverable Risk Scoring

#### Problem Statement
Some consignments have a higher likelihood of delivery failure based on:
- Problematic customer accounts (history of refusals, disputes)
- Challenging delivery areas (access issues, security concerns)
- Specific postal codes with high failure rates

#### Solution
When a **Consignment** is created in Salesforce:
1. A Record-Triggered Flow invokes the `NonDeliverableScorer` class
2. The system evaluates the consignment against configurable rules stored in Custom Metadata
3. Risk scores are cumulative across multiple matching rules
4. If total score reaches **70% or higher**, the consignment is flagged as **Likely Non-Deliverable**
5. Detailed reasons are saved for audit and operational review

#### Key Features
- ✅ Configurable rules via Custom Metadata (no code changes required)
- ✅ Three rule types: BilledTo Account, Postal Code, and Area/Suburb
- ✅ Cumulative scoring model
- ✅ Full audit trail with detailed reasons
- ✅ Bulkified for high-volume processing

---

## 🏗️ Architecture

```
┌─────────────────────────────────────────────────────────────────────────────┐
│                         SALESFORCE ORG                                       │
├─────────────────────────────────────────────────────────────────────────────┤
│                                                                              │
│  ┌──────────────────┐    ┌──────────────────┐    ┌──────────────────┐       │
│  │      CASE        │    │   CONSIGNMENT    │    │ TRACKING EVENT   │       │
│  │  (Missed Delivery)│    │                  │    │ (Driver Location)│       │
│  └────────┬─────────┘    └────────┬─────────┘    └──────────────────┘       │
│           │                       │                                          │
│           ▼                       ▼                                          │
│  ┌──────────────────┐    ┌──────────────────┐                               │
│  │ Record-Triggered │    │ Record-Triggered │                               │
│  │      FLOW        │    │      FLOW        │                               │
│  └────────┬─────────┘    └────────┬─────────┘                               │
│           │                       │                                          │
│           ▼                       ▼                                          │
│  ┌──────────────────┐    ┌──────────────────┐                               │
│  │ MissedDelivery   │    │ NonDeliverable   │                               │
│  │ LocationValidator│    │     Scorer       │                               │
│  │  (@future)       │    │  (Invocable)     │                               │
│  └────────┬─────────┘    └────────┬─────────┘                               │
│           │                       │                                          │
│           ▼                       ▼                                          │
│  ┌──────────────────┐    ┌──────────────────┐                               │
│  │  Positionstack   │    │ Custom Metadata  │                               │
│  │   API (Geocode)  │    │ (Scoring Rules)  │                               │
│  └──────────────────┘    └──────────────────┘                               │
│                                                                              │
└─────────────────────────────────────────────────────────────────────────────┘
```

---

## 📁 Project Structure

```
force-app/
└── main/
    └── default/
        ├── classes/
        │   ├── MissedDeliveryLocationValidator.cls
        │   ├── MissedDeliveryLocationValidator.cls-meta.xml
        │   ├── MissedDeliveryLocationValidatorTest.cls
        │   ├── MissedDeliveryLocationValidatorTest.cls-meta.xml
        │   ├── NonDeliverableScorer.cls
        │   ├── NonDeliverableScorer.cls-meta.xml
        │   ├── NonDeliverableScorerTest.cls
        │   └── NonDeliverableScorerTest.cls-meta.xml
        │
        ├── customMetadata/
        │   ├── Non_Deliverable_Rule.BilledTo_ProblemCustomer1.md-meta.xml
        │   ├── Non_Deliverable_Rule.PostalCode_2000.md-meta.xml
        │   └── Non_Deliverable_Rule.Area_Soweto.md-meta.xml
        │
        ├── objects/
        │   ├── Case/
        │   │   └── fields/
        │   │       ├── Location_Mismatch__c.field-meta.xml
        │   │       ├── Location_Mismatch_Distance__c.field-meta.xml
        │   │       └── Location_Mismatch_Notes__c.field-meta.xml
        │   │
        │   ├── Consignment__c/
        │   │   └── fields/
        │   │       ├── Non_Deliverable_Score__c.field-meta.xml
        │   │       ├── Likely_Non_Deliverable__c.field-meta.xml
        │   │       ├── Non_Deliverable_Reasons__c.field-meta.xml
        │   │       ├── Receiver_Lat__c.field-meta.xml
        │   │       └── Receiver_Lon__c.field-meta.xml
        │   │
        │   └── Tracking_Events__c/
        │       └── fields/
        │           ├── Driver_Latitude__c.field-meta.xml
        │           └── Driver_Longitude__c.field-meta.xml
        │
        ├── flows/
        │   ├── Case_Missed_Delivery_Location_Validation.flow-meta.xml
        │   └── Consignment_Non_Deliverable_Scoring.flow-meta.xml
        │
        └── remoteSiteSettings/
            └── Positionstack_API.remoteSite-meta.xml
```

---

## 🔧 Configuration

### Missed Delivery Location Validator

| Setting | Location | Default | Description |
|---------|----------|---------|-------------|
| Distance Threshold | `MissedDeliveryLocationValidator.cls` | 500 meters | Maximum allowed distance between driver and receiver |
| API Endpoint | `MissedDeliveryLocationValidator.cls` | Positionstack | Geocoding API endpoint |
| Test Email | `MissedDeliveryLocationValidator.cls` | `null` | Set to specific email for testing, `null` for Case Owner |

### Non-Deliverable Scorer

| Setting | Location | Default | Description |
|---------|----------|---------|-------------|
| Score Threshold | `NonDeliverableScorer.cls` | 70% | Minimum score to flag as likely non-deliverable |
| Rules | Custom Metadata | - | Configure via `Non_Deliverable_Rule__mdt` |

### Custom Metadata Rules

| Field | Type | Description |
|-------|------|-------------|
| Rule_Type__c | Picklist | `BilledTo`, `PostalCode`, or `Area` |
| Value__c | Text | The value to match against |
| Score__c | Number | Score percentage to add when matched (0-100) |
| Active__c | Checkbox | Enable/disable the rule |

---

## 🚀 Execution Flow

### Missed Delivery Case Flow

```
1. Case Created (Type = "Missed Delivery")
         │
         ▼
2. Record-Triggered Flow Fires
         │
         ▼
3. Invocable Action Called
   └─► validateLocation()
         │
         ▼
4. @future Method Queued
   └─► validateLocationAsync()
         │
         ▼
5. Query Tracking Event
   └─► Get Driver Coordinates
         │
         ▼
6. Query Consignment
   └─► Get Receiver Address
         │
         ▼
7. HTTP Callout to Positionstack
   └─► Geocode Receiver Address
         │
         ▼
8. Calculate Haversine Distance
         │
         ├─► Distance ≤ 500m → No Action
         │
         └─► Distance > 500m
               │
               ▼
         9. Update Case
            └─► Location_Mismatch__c = true
               │
               ▼
         10. Send Email to Case Owner
```

### Consignment Scoring Flow

```
1. Consignment Created
         │
         ▼
2. Record-Triggered Flow Fires
         │
         ▼
3. Invocable Action Called
   └─► calculateScore()
         │
         ▼
4. Load Active Rules from Custom Metadata
         │
         ▼
5. Evaluate Each Rule Type
   ├─► BilledTo Match? → Add Score
   ├─► PostalCode Match? → Add Score
   └─► Area Match? → Add Score
         │
         ▼
6. Calculate Total Score
         │
         ├─► Score < 70% → Update Consignment (not flagged)
         │
         └─► Score ≥ 70%
               │
               ▼
         7. Update Consignment
            ├─► Likely_Non_Deliverable__c = true
            ├─► Non_Deliverable_Score__c = X%
            └─► Non_Deliverable_Reasons__c = [details]
```

---

## 📊 Custom Objects & Fields

### Case (Standard Object)

| Field | API Name | Type | Description |
|-------|----------|------|-------------|
| Location Mismatch | `Location_Mismatch__c` | Checkbox | True if driver was far from receiver |
| Location Mismatch Distance | `Location_Mismatch_Distance__c` | Number | Distance in meters |
| Location Mismatch Notes | `Location_Mismatch_Notes__c` | Long Text | Detailed mismatch information |

### Consignment__c (Custom Object)

| Field | API Name | Type | Description |
|-------|----------|------|-------------|
| Non-Deliverable Score | `Non_Deliverable_Score__c` | Percent | Risk score (0-100%) |
| Likely Non-Deliverable | `Likely_Non_Deliverable__c` | Checkbox | True if score ≥ 70% |
| Non-Deliverable Reasons | `Non_Deliverable_Reasons__c` | Long Text | Breakdown of matched rules |
| Receiver Lat | `Receiver_Lat__c` | Text | Geocoded latitude |
| Receiver Lon | `Receiver_Lon__c` | Text | Geocoded longitude |

### Tracking_Events__c (Custom Object)

| Field | API Name | Type | Description |
|-------|----------|------|-------------|
| Driver Latitude | `Driver_Latitude__c` | Number | Driver's GPS latitude |
| Driver Longitude | `Driver_Longitude__c` | Number | Driver's GPS longitude |

---

## 🧪 Testing

### Run Apex Tests

```bash
sf apex run test -n MissedDeliveryLocationValidatorTest -r human -o MyOrg
sf apex run test -n NonDeliverableScorerTest -r human -o MyOrg
```

---

## 📧 Email Notifications

### Location Mismatch Email

When a location mismatch is detected, an HTML email is sent containing:

- 🔴 Alert header with mismatch warning
- 📋 Case details with direct link to Case record
- 📍 Location details (driver vs receiver coordinates)
- 📏 Distance calculation and threshold
- ✅ Action required section
- 🔗 One-click button to open Case in Salesforce

### Email Configuration

To test with a specific email address, modify `MissedDeliveryLocationValidator.cls`:

```apex
// For testing - sends to specific email
private static final String TEST_EMAIL = 'your.email@example.com';

// For production - sends to Case Owner
private static final String TEST_EMAIL = null;
```

## 🐛 Troubleshooting

### Common Issues

| Issue | Cause | Solution |
|-------|-------|----------|
| "Uncommitted work pending" error | Callout after DML in same transaction | Ensure `@future(callout=true)` is used |
| "Unauthorized endpoint" error | Remote Site Setting missing | Add Positionstack to Remote Site Settings |
| Email not received | TEST_EMAIL set incorrectly | Check TEST_EMAIL constant or Case Owner email |
| Score always 0 | No matching rules | Add rules to Custom Metadata |
| Geocoding returns no results | Invalid address format | Check address fields on Consignment |

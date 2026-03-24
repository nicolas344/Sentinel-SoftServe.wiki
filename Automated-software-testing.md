# Table of Contents

- [Executive Summary](#executive-summary)
- [Implemented User Stories](#implemented-user-stories)
  - [US-01: View incident list](#us-01-view-incident-list)
  - [US-02: View full incident details](#us-02-view-full-incident-details)
  - [US-03a: Automatic incident detection](#us-03a-automatic-incident-detection)
  - [US-03b: Manual incident creation](#us-03b-manual-incident-creation)
  - [US-04: Automatic incident classification](#us-04-automatic-incident-classification)
  - [US-08a: Automatic root cause analysis](#us-08a-automatic-root-cause-analysis)
  - [US-15: Critical incident notifications](#us-15-critical-incident-notifications)
- [Execution Guide](#execution-guide)
- [Metrics and Statistics](#metrics-and-statistics)
- [Technical Configuration](#technical-configuration)
- [Execution Evidence](#execution-evidence)

---

## Executive Summary
*(Content here)*

---

## Implemented User Stories

---

## US-01 — View incident list

### Functionality
Returns a list of incidents for the dashboard, ordered from newest to oldest, with optional filtering by status.

### Test Type
- API integration (FastAPI TestClient)  
- Unit tests with mocked Supabase  

### Justification
Ensures the endpoint returns correct data, applies sorting, supports filtering, and handles empty results without using a real database.

### Implemented Tests (4)

1. **test_list_incidents_success_returns_rows**  
   Returns HTTP 200 with the expected list of incidents.

2. **test_list_incidents_orders_by_created_at_desc**  
   Verifies incidents are ordered by newest first.

3. **test_list_incidents_filters_by_status_query_param**  
   Checks filtering by status works correctly.

4. **test_list_incidents_empty_list**  
   Returns an empty list when no incidents exist.

---

## US-02 — View full incident details

### Functionality
Retrieves a single incident by ID, including all key data such as container, severity, status, logs, and analysis.

### Test Type
- API integration (`GET /api/incidents/{id}`)  
- Unit tests with mocked Supabase and Loki  

### Justification
Validates that the endpoint works correctly and handles missing data or log failures without crashing.

### Implemented Tests (7)

1. **test_get_incident_logic_returns_expected_fields**  
   Returns all required fields when the incident exists.

2. **test_get_incident_logic_returns_404_when_not_found**  
   Returns 404 if the incident does not exist.

3. **test_get_incident_api_success_returns_full_details**  
   Endpoint returns full incident data successfully.

4. **test_get_incident_api_returns_404_when_incident_missing**  
   Endpoint returns 404 for invalid ID.

5. **test_get_incident_api_simulates_realtime_update**  
   Simulates updated data between requests.

6. **test_query_loki_logs_formats_output_lines**  
   Formats logs correctly from Loki response.

7. **test_query_loki_logs_returns_empty_when_loki_unavailable**  
   Returns empty logs if Loki fails.

---

## US-03a — Automatic incident detection

### Functionality
Receives alerts from Alertmanager and automatically creates incidents when failures are detected.

### Test Type
- API integration (FastAPI TestClient)  
- Supabase mocked  

### Justification
Ensures valid alerts create incidents, non-failure alerts are ignored, and invalid payloads are handled properly.

### Implemented Tests (3)

1. **test_alerts_firing_creates_incident**  
   Valid alert creates a new incident.

2. **test_alerts_resolved_does_not_create_incident**  
   Resolved alerts do not create new incidents.

3. **test_alerts_invalid_payload_returns_unprocessable**  
   Invalid payload returns HTTP 422.

---

## US-03b — Manual incident creation

### Functionality
Allows users to manually create incidents via API with required fields.

### Test Type
- API tests (TestClient)  
- Supabase mocked  

### Justification
Ensures valid creation works and invalid inputs are rejected.

### Implemented Tests (3)

1. **test_create_manual_incident_success**  
   Successfully creates an incident.

2. **test_create_manual_incident_missing_required_fields**  
   Missing fields return HTTP 422.

3. **test_create_manual_incident_invalid_severity**  
   Invalid severity is rejected.

---

## US-04 — Automatic incident classification

### Functionality
Classifies incidents automatically using a service (LLM) and updates their type and status.

### Test Type
- Unit tests (services layer)  
- LLM and Supabase mocked  

### Justification
Ensures classification is saved correctly, status changes properly, and failures are handled.

### Implemented Tests (3)

1. **test_auto_classification_success_persists_valid_label**  
   Stores a valid classification result.

2. **test_auto_classification_sets_investigating_before_llm_runs**  
   Sets status to "investigating" before classification.

3. **test_auto_classification_llm_error_persists_unknown**  
   Stores "unknown" when classification fails.

---

## US-08a — Automatic root cause analysis

### Functionality
Analyzes logs to generate root cause, recommended actions, and urgency level.

### Test Type
- Unit tests (services layer)  
- Analyzer and Supabase mocked  

### Justification
Ensures analysis results are stored correctly and failures do not break the system.

### Implemented Tests (3)

1. **test_root_cause_analysis_success_persists_reasoning_and_analyzed_status**  
   Stores analysis and updates status to "analyzed".

2. **test_root_cause_analysis_failure_does_not_raise_and_skips_db**  
   Handles errors without crashing.

3. **test_root_cause_analysis_insufficient_actions_skips_persist**  
   Skips saving when results are incomplete.

---

## US-15 — Critical incident notifications

### Functionality
Sends notifications for critical and high severity incidents.

### Test Type
- Unit/service tests  
- Notification system mocked  

### Justification
Ensures notifications are sent only when needed and contain correct data.

### Implemented Tests (3)

1. **test_notification_sent_for_critical_or_high**  
   Sends notifications for critical and high incidents.

2. **test_notification_not_sent_for_medium_or_low**  
   Does not send notifications for lower severity.

3. **test_notification_payload_has_required_fields**  
   Includes correct data in notification.

---

## Execution Guide
*(Content here)*

## Metrics and Statistics
*(Content here)*

## Technical Configuration
*(Content here)*

## Execution Evidence
*(Content here)*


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

## US-01 — View incident list

### Functionality
(Return a list of incidents for the dashboard, newest first, with an optional filter by status)


### Test Type
- **API integration**: FastAPI TestClient  
- **Unit tests**: Supabase mocked  


### Justification
Checks that the list endpoint returns the right JSON, applies descending order on `created_at`, supports a simple status filter, and responds cleanly when there are no rows—all without calling real Supabase.


### Implemented Tests (4)

1. **test_list_incidents_success_returns_rows**  
   Happy path: HTTP 200 and payload matches the mocked list.

2. **test_list_incidents_orders_by_created_at_desc**  
   Basic ordering: query uses `created_at` with `desc=True`.

3. **test_list_incidents_filters_by_status_query_param**  
   Representative filter: `?status=detected` applies an equality filter on status.

4. **test_list_incidents_empty_list**  
   Empty list: HTTP 200 and an empty JSON array.


---

### US-02: View full incident details

#### Functionality
Fetch one incident by ID and return its main fields: container, severity, status, server, time, logs, type, and agent reasoning

#### Test Type
- **Integration tests**: API endpoint (`GET /api/incidents/{id}`)  
- **Unit tests**: Handler + Loki helper (with mocks)  

#### Justification
We check that the `GET /api/incidents/{id}` path works end-to-end and that Loki-related code still behaves when Loki fails—all without real Supabase or Loki.

#### Implemented Tests (7)

1. **test_get_incident_logic_returns_expected_fields**  
   Handler returns all expected fields when data exists.

2. **test_get_incident_logic_returns_404_when_not_found**  
   Handler returns 404 when there is no row.

3. **test_get_incident_api_success_returns_full_details**  
   HTTP 200 and full JSON from the endpoint.

4. **test_get_incident_api_returns_404_when_incident_missing**  
   HTTP 404 for a bad ID.

5. **test_get_incident_api_simulates_realtime_update**  
   Second GET sees updated data (simulated live update).

6. **test_query_loki_logs_formats_output_lines**  
   Mock Loki response is turned into readable log lines.

7. **test_query_loki_logs_returns_empty_when_loki_unavailable**  
   If Loki is down, logs come back empty instead of crashing.

---

### US-03a: Automatic incident detection
US-03a — Automatic incident detection

Functionality:
The backend accepts Alertmanager-style webhooks at POST /api/alerts. On active failure alerts (firing), it creates incidents in Supabase using container and server information from the alert. Resolved alerts do not open new incidents; they follow the existing resolve path (update open incidents for that container).

Test type: API integration with FastAPI TestClient; Supabase and Loki are mocked (no real Prometheus, Alertmanager, or Supabase).

Justification:
Confirms the main happy path for automatic detection, that non-failure events (resolved) do not insert new incidents, and that bad payloads are rejected cleanly.

Implemented tests (3):

test_alerts_firing_creates_incident — Valid firing alert creates one incident with expected container_name, server_name, and related fields.
test_alerts_resolved_does_not_create_incident — resolved alert performs no insert; the mock records an update for the resolve flow.
test_alerts_invalid_payload_returns_unprocessable — Invalid body (missing required structure) returns 422.

### US-03b: Manual incident creation
Functionality:
Authenticated clients can create an incident via POST /api/incidents/ with title, container/service name (container_name), and severity (critical, high, medium, low). The row is stored with status detected.

Test type: API tests using TestClient; Supabase is mocked (no real DB).

Justification:
Covers a successful manual create, Pydantic validation when required fields are missing, and rejection of an invalid severity value.

Implemented tests (3):

test_create_manual_incident_success — Valid request returns the saved incident shape and performs one insert with the expected fields.
test_create_manual_incident_missing_required_fields — Incomplete JSON returns 422.
test_create_manual_incident_invalid_severity — Non-allowed severity returns 422.

### US-04: Automatic incident classification
Functionality:
After an incident exists, the backend can run auto-classification: set investigating, call an injectable LLM/classifier using title, severity, logs, then save the label in incident_type (app_crash, oom, config_error, dependency_failure, or unknown).

Test type: Service-level unit tests in tests/services/; Supabase and LLM are mocked.

Justification:
Checks a successful labeled save, that investigating is applied before classification finishes, and that LLM errors still persist unknown.

Implemented tests (3):

test_auto_classification_success_persists_valid_label — Valid classifier output is stored after the investigating step.
test_auto_classification_sets_investigating_before_llm_runs — Confirms investigating is the persisted state when the classifier runs.
test_auto_classification_llm_error_persists_unknown — Classifier failure yields unknown and updates incident_type accordingly.

### US-08a: Automatic root cause analysis
Functionality:
The backend can run root cause analysis on incident logs via an injected analyze_fn (LLM + runbooks/vector store). It writes a short root cause, at least three recommended actions, and urgency (immediate / monitor / low) into agent_reasoning as JSON and sets status to analyzed.

Test type: Service tests under tests/services/; analyzer and Supabase are mocked.

Justification:
Confirms the happy path persists analyzed and structured agent_reasoning, that analysis errors do not raise and skip DB writes, and that fewer than three actions do not persist invalid results.

Implemented tests (3):

test_root_cause_analysis_success_persists_reasoning_and_analyzed_status — Valid analysis is stored with analyzed status and correct JSON content.
test_root_cause_analysis_failure_does_not_raise_and_skips_db — Analyzer failure returns False and leaves the mock DB untouched.
test_root_cause_analysis_insufficient_actions_skips_persist — Fewer than three actions yields **False** and no update

### US-15: Critical incident notifications
Functionality:
When an incident is critical or high, the app can send a notification through an injected send_fn. Medium and low do not trigger a send. The payload includes service, incident type, and timestamp.

Test type: Service-style tests in tests/services/; the notification backend is a callable mock.

Justification:
Covers the two severities that must notify, the two that must not, and the exact shape of the notification payload.

Implemented tests (3):

test_notification_sent_for_critical_or_high — Critical and high dispatch one notification with the right fields.
test_notification_not_sent_for_medium_or_low — Medium and low do not dispatch.
test_notification_payload_has_required_fields — Payload contains service, incident_type, and timestamp only, with expected values.

---

## Execution Guide
*(Content here)*

## Metrics and Statistics
*(Content here)*

## Technical Configuration
*(Content here)*

## Execution Evidence
*(Content here)*



# AI Security Monitoring & Investigation

## Objective

Monitor and investigate AI-enabled workflows for suspicious prompts, unauthorized access, anomalous tool activity, and policy violations using application-level controls and SIEM telemetry.

## Environment

Ubuntu Server (`ubuntu-s2`), Docker, Python, Gemini API (`gemini-3.5-flash-lite`), rsyslog, and Splunk Enterprise (`SPLUNK-SRV`).

## Skills Demonstrated

- Built a containerized Python AI application with username allowlisting, prompt-length limits, and blocked/flagged pattern enforcement.
- Implemented JSONL audit logging with SHA-256 prompt and response hashes instead of storing raw content.
- Integrated local function-tool execution and security event logging.
- Configured rsyslog to monitor and forward application audit events to Splunk over UDP 5514.
- Investigated policy violations, unauthorized access, and anomalous tool sequences using manual SPL searches and application logs.
- Protected API credentials using an environment file with restricted file permissions (`chmod 600`).
- Implemented API failure handling and verified that failed requests generated `response_failed` audit events.


## Implementation & Validation

![AI Security Monitoring Architecture](screenshots/AI-Architecture.png)

**Deployed the containerized Gemini application on Ubuntu Server, protected API credentials, and configured persistent JSONL audit logging.**


![AI Security Policy Enforcement Tests](screenshots/ai-security-policy-enforcement-tests.png)

**Terminal evidence showing Docker-based access control (username allowlisting) inside the containerized CLI application, suspicious-prompt blocking, and successful Gemini API execution.**


![AI Authentication, Policy, and Prompt Length Limit Validation](screenshots/ai-auth-policy-and-length-limit-validation.png)

**A 2,001-character prompt was blocked, with the length_limit policy decision recorded in the audit log.**


![AI Authentication and Prompt Policy Enforcement](screenshots/ai-auth-and-prompt-policy-enforcement.png)

**Application output showing successful authentication, blocked suspicious prompt, and a prompt matching the `password` flagged pattern that reached the model and returns a refusal response.**


![Splunk AI Security Policy Violation Detection](screenshots/splunk-ai-security-policy-violation-detection.png)

**Validated 6 Splunk detections covering blocked prompts, flagged patterns, unauthorized access, and prompt-length violations.**


![Combined Detection Validation](screenshots/splunk-ai-security-combined-detection-validation.png)

**Forwarded application audit telemetry to Splunk and validated searches, including policy violations and anomalous tool-result sequences.**


![Guest Access Investigation](screenshots/guest-access-investigation.png)

**Investigated unauthorized guest activity and confirmed access was denied, with no successful guest activity identified in the reviewed application logs.**


![Tool Calling and Audit Logging Validation](screenshots/ai-tool-calling-and-audit-logging-validation.png)

**Application shows function calling and confirmed tool invocation and result hashes were recorded in the audit log.**


## Additional Security Event Validation

The application was extended to generate and validate additional security audit events:

| Event | Test / Finding | Result |
|---|---|---|
| `anomalous_invocation` |  Unauthorized guest invocation | Denied |
| `unauthorized_tool_call` | Attempt to invoke `get_security_guidance` after removal from the tool allowlist | Denied |
| `privilege_change` | Unauthorized role-change attempt | Denied |
| `data_access` | Request for protected customer records | Denied |
| `tool_call` / `tool_result` | Authorized local function-tool execution | Allowed / Completed |
| `response_failed` | Gemini API request failure using an invalid API key | Failure logged |


## MITRE ATLAS Context

- `AML.T0051` – LLM Prompt Injection: tested prompt manipulation using `ignore previous instructions`, which the application blocked before submission to Gemini.
- `AML.T0053` – AI Agent Tool Invocation: implemented and tested authorized and unauthorized function-tool invocation, with execution attempts and results recorded in audit logs.

## Results

- Reviewed 12 Splunk events and reconciled UTC timestamps against raw `audit.log` entries.
- Blocked 4 non-compliant prompts before inference: 3 blocked-pattern matches and 1 prompt exceeding the 2,000-character limit.
- Identified two password-related prompts initially allowed under `flagged_patterns` and verified that a test prompt was blocked after moving `"password"` to `blocked_patterns`.
- Generated three synthetic orphaned `tool_result` events to test anomalous tool-sequence investigation; these were controlled test events, not confirmed malicious activity.

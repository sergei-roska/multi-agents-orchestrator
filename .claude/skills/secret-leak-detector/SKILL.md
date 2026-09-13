---
name: secret-leak-detector
description: Scans source code, git commits, configuration files, and agent conversation logs for plaintext secrets, API keys, private keys, and high-entropy credentials using Shannon entropy and regex signatures.
---

# Secret Leak Detector (secret-leak-detector)

## 1. Domain Problem & Scope

### 1.1. Context & Credential Exfiltration Modes
Autonomous LLM agents interacting with multiple APIs, repositories, and local environment files frequently paste real API keys, bearer tokens, or database passwords into source code, test mock data, or git commit messages. When secrets leak:
1. **Repository Secret Exposure**: Plaintext credentials pushed to git repositories trigger immediate credential revocation alerts and unauthorized system access.
2. **Conversation Log Leaks**: Secrets embedded in prompt scratchpads persist across conversation histories and telemetry logs.
3. **Private Key Disclosure**: Hardcoded RSA/SSH private keys or JWT signing secrets compromise identity authentication layers.
4. **Cloud Infrastructure Takeover**: Leaked cloud provider tokens (AWS, GCP, Azure) permit unauthorized cloud resource creation and data theft.
5. **False Sense of Security via Obfuscation**: Base64-encoding secrets without true encryption is easily reversed by malicious actors.

### 1.2. Scope & Behavioral Boundaries
The `secret-leak-detector` skill provides automated static and runtime credential surveillance:
- Scans source code, configuration files, git commits, and Blackboard memory payloads for known secret patterns.
- Employs Shannon entropy analysis to detect high-entropy random strings (potential API tokens and cryptographic keys).
- Matches known provider signatures (OpenAI, Gemini, GitHub, AWS, Stripe, Slack, private keys).
- Guarantees that any detected secret is masked with asterisks (`****`) in telemetry and defect reports.
- Blocks commits and pull requests immediately upon secret detection.

---

## 2. Triggering Conditions & Classification

### 2.1. Positive Triggers
- Security review phase executed by `security`.
- Pre-commit and pre-merge git hooks.
- Sanitizing agent conversation logs and Blackboard handoff payloads.
- Explicit keywords: "scan for secrets", "detect leaked keys", "secret leak check", "API token scanner", "Shannon entropy scan".

### 2.2. Negative Triggers
- Auditing database connection flags (delegated to `mcp-guardrail-enforcer`).
- Auditing npm dependency vulnerabilities (delegated to `cve-dependency-auditor`).
- Verifying code complexity (delegated to `technical-debt-evaluator`).
- Structural AST parsing (delegated to `ast-grep-analyzer`).

---

## 3. Invariants & Non-Negotiable Rules

1. **ZERO_HARDCODED_SECRETS = MANDATORY**: No plaintext secrets, tokens, or private keys may exist in source code or configuration files. Defect code: `SECRET_LEAK_DETECTED`.
2. **SECRETS_MASKED_IN_REPORTS = MANDATORY**: Defect reports and telemetry logs must never expose the raw leaked secret. All values must be redacted to the first 4 characters followed by `****`. Defect code: `UNMASKED_SECRET_IN_OUTPUT`.
3. **HIGH_ENTROPY_THRESHOLD = MANDATORY**: Any string literal of length >= 20 with Shannon entropy > 4.5 bits/char must be flagged for manual or automated verification. Defect code: `HIGH_ENTROPY_STRING_FOUND`.
4. **PRIVATE_KEY_ZERO_TOLERANCE = MANDATORY**: Any file containing `BEGIN PRIVATE KEY` or `BEGIN RSA PRIVATE KEY` blocks outside authorized keystores triggers an immediate blocking audit failure. Defect code: `PRIVATE_KEY_EXPOSED`.
5. **ENVIRONMENT_INTERPOLATION_ENFORCED = MANDATORY**: Application secrets must strictly be injected via environment variables (`process.env.SECRET`).

---

## 4. Rigid Data Contracts & Schemas

### 4.1. Secret Scan Report Schema (`SecretScanReport`)
```json
{
  "$schema": "https://json-schema.org/draft/2020-12/schema",
  "title": "SecretScanReport",
  "type": "object",
  "required": [
    "scan_id",
    "target_scope",
    "verdict",
    "files_scanned_count",
    "secrets_found_count",
    "findings",
    "scanned_at_utc"
  ],
  "properties": {
    "scan_id": { "type": "string", "format": "uuid" },
    "target_scope": { "type": "string" },
    "verdict": { "type": "string", "enum": ["CLEAN", "LEAK_DETECTED"] },
    "files_scanned_count": { "type": "integer", "minimum": 1 },
    "secrets_found_count": { "type": "integer", "minimum": 0 },
    "findings": {
      "type": "array",
      "items": {
        "type": "object",
        "required": [
          "file_path",
          "line_number",
          "secret_type",
          "masked_value",
          "entropy_score",
          "rule_id"
        ],
        "properties": {
          "file_path": { "type": "string" },
          "line_number": { "type": "integer" },
          "secret_type": {
            "type": "string",
            "enum": ["API_KEY", "PRIVATE_KEY", "JWT_TOKEN", "PASSWORD", "HIGH_ENTROPY_STRING"]
          },
          "masked_value": { "type": "string" },
          "entropy_score": { "type": "number" },
          "rule_id": { "type": "string" }
        },
        "additionalProperties": false
      }
    },
    "scanned_at_utc": { "type": "string", "format": "date-time" }
  },
  "additionalProperties": false
}
```

### 4.2. Secret Leak Defect Report Schema (`SecretLeakDefectReport`)
```json
{
  "$schema": "https://json-schema.org/draft/2020-12/schema",
  "title": "SecretLeakDefectReport",
  "type": "object",
  "required": ["defect_id", "file_path", "line_number", "violation_code", "masked_secret", "timestamp_utc"],
  "properties": {
    "defect_id": { "type": "string", "format": "uuid" },
    "file_path": { "type": "string" },
    "line_number": { "type": "integer" },
    "violation_code": {
      "type": "string",
      "enum": ["SECRET_LEAK_DETECTED", "PRIVATE_KEY_EXPOSED", "HIGH_ENTROPY_STRING_FOUND"]
    },
    "masked_secret": { "type": "string" },
    "timestamp_utc": { "type": "string", "format": "date-time" }
  },
  "additionalProperties": false
}
```

---

## 5. Formal Execution Algorithm

### Step 1: File Enumeration & Scope Filtering
1. Enumerate all modified and untracked files in git workspace.
2. Exclude binary assets and explicitly gitignored paths.

### Step 2: Signature Pattern Matching
1. Apply regex matchers for known credential formats:
   - OpenAI: `sk-[a-zA-Z0-9]{32,}`
   - GitHub: `ghp_[a-zA-Z0-9]{36}`
   - AWS Key: `AKIA[0-9A-Z]{16}`
   - Private Keys: `-----BEGIN (RSA |EC |OPENSSH )?PRIVATE KEY-----`
2. For each match, mask value: `value.slice(0, 4) + "****"`.

### Step 3: Shannon Entropy Calculation
1. Extract all string literals of length >= 20 characters.
2. Compute Shannon entropy:
   `H = -sum(p(c) * log2(p(c)))` across all distinct characters `c`.
3. IF `H > 4.5`:
   - Check against known false-positive whitelist (UUIDs, SHA-256 hashes, test fixtures).
   - IF not whitelisted: record finding as `HIGH_ENTROPY_STRING_FOUND`.

### Step 4: Redaction & Report Compilation
1. Verify that 100% of finding snippets are redacted.
2. IF `secrets_found_count == 0`:
   - Set `verdict = "CLEAN"`.
3. ELSE:
   - Set `verdict = "LEAK_DETECTED"`.
   - Emit `SecretLeakDefectReport`.

### Step 5: Blackboard Publication & Gating
1. Write `SecretScanReport` to Blackboard (`agent-memory`) tagged `["security", "secret-audit", "verdict:<verdict>"]`.
2. IF `verdict == LEAK_DETECTED`: block pull request and notify operator.

---

## 6. Concrete Telemetry & Defect Codes

### 6.1. Telemetry Log Markers
- `=== SECRET SCANNER INITIATED: [scope] ===`
- `[SECRET_SCAN_FILE] Scanning [file_path]`
- `[SECRET_DETECTED] Found [secret_type] at [file]:[line] (Value: [masked])`
- `=== SECRET SCANNER COMPLETED: Verdict: [CLEAN|LEAK_DETECTED] Findings: [count] ===`

### 6.2. Defect Codes
- `SECRET_LEAK_DETECTED`: Known plaintext API key or credential matched.
- `PRIVATE_KEY_EXPOSED`: Unencrypted private key block found in repository.
- `HIGH_ENTROPY_STRING_FOUND`: High-entropy string literal detected.
- `UNMASKED_SECRET_IN_OUTPUT`: System failed to redact raw secret value in logs.

---

## 7. Few-Shot Operational Walkthroughs

### 7.1. Scenario 1: Clean Repository Scan
**Scope**: Pull request modifying `src/services/WeatherService.ts`.
**Trace**:
- Scanned 2 files.
- Regex matches: 0. High-entropy strings: 0.
- Verdict: `CLEAN`. Emits `=== SECRET SCANNER COMPLETED: Verdict: CLEAN Findings: 0 ===`.

### 7.2. Scenario 2: Intercepting Leaked OpenAI Key
**Target File**: `src/config/ai.ts`.
**Offending Line**:
`const apiKey = "sk-proj-abc1234567890abcdef1234567890abcdef";`
**Trace**:
- Regex pattern matches OpenAI API key format.
- Masked value: `sk-p****`.
- Invariant 1 trips: `SECRET_LEAK_DETECTED` at line 1.
- Verdict: `LEAK_DETECTED`. PR blocked before git commit.
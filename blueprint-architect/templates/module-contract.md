# Module Contract

## `<Module name>`

**Purpose:** `<What this module owns and why it exists>`

**Owner:** `<team/member/role or unassigned>`

**Status:** `Proposed | Approved | Implemented | Verified`

### Responsibilities

- `<single cohesive responsibility>`

### Non-responsibilities

- `<explicit boundary to prevent scope leakage>`

### Dependencies

| Dependency | Direction | Why needed | Contract/status |
|---|---|---|---|
| `<module/service>` | `uses / provides to` | `<reason>` | `<approved/proposed>` |

### Inputs and outputs

```text
Input: <validated data/event/request>
Output: <result/event/response>
Failures: <typed errors, retry behavior, and caller responsibility>
```

### Invariants and security

- `<authorization, data integrity, idempotency, privacy, or trust-boundary rule>`

### Acceptance criteria

- [ ] `<observable behavior and how it is checked>`

### Test evidence required

- `<unit/integration/security/e2e case, fixture, and expected result>`

### Open decisions

| Decision | Why it matters | Options/evidence | Owner | Status |
|---|---|---|---|---|
| `<decision>` | `<impact>` | `<options>` | `<owner>` | `Open` |

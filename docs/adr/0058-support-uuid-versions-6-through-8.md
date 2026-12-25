---
status: "accepted"
---
# Support UUID Versions 6 Through 8

## Context and Problem Statement

TAMS UUID validation currently permits versions 1-5, predating [RFC9562](https://www.rfc-editor.org/rfc/rfc9562), which obsoletes RFC4122 and adds versions 6, 7 and 8.
UUIDv6 and UUIDv7 provide time-ordered identifiers that can improve database index locality, while UUIDv8 allows custom constructs, such as name-based identifiers derived using SHA-256.
However, RFC9562 states that "UUIDv8's uniqueness will be implementation specific and MUST NOT be assumed", whereas TAMS relies on separate resources having unique identifiers.

## Considered Options

* Option 1: Continue to allow only UUID versions 1-5
* Option 2: Allow UUID versions 1-7, excluding UUIDv8
* Option 3: Allow UUID versions 1-8 with an explicit UUIDv8 uniqueness requirement

## Decision Outcome

Preferred option: Option 3, because custom identifier generation is useful and need not be prohibited when implementations remain responsible for meeting TAMS uniqueness requirements.
Add explicit note regarding UUIDv8 to the relevant ID schemas.

### Consequences

* Good, because previously valid identifiers remain valid and implementations can opt into newer UUID versions.
* Good, because TAMS supports time-ordered and custom identifiers without prescribing a generation algorithm.
* Bad, because interoperability with NMOS or other systems strictly verifying UUID versions might be affected.

### Implementation

Proposed in [PR #249](https://github.com/bbc/tams/pull/249).

## Pros and Cons of the Options

### Option 1: Continue to allow only UUID versions 1-5

* Good, because no changes are required.
* Bad, because useful/more efficient ID types are excluded.

### Option 2: Allow UUID versions 1-7, excluding UUIDv8

* Good, because time-ordered identifiers are supported, improving database efficiency.
* Bad, because custom schemes are excluded even when they satisfy uniqueness requirements.
* Bad, because interoperability with NMOS or other systems strictly verifying UUID versions might be affected.

### Option 3: Allow UUID versions 1-8 with an explicit UUIDv8 uniqueness requirement

* Good, because all these RFC9562 versions are supported.
* Neutral, because use of UUIDv8 requires implementers to ensure they satisfy the uniqueness constraint, or accept the interoperability risk of failing to do so.
* Bad, because interoperability with NMOS or other systems strictly verifying UUID versions might be affected.

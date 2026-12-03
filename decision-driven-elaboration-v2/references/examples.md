# Worked examples

Examples illustrate the method, not requirements or defaults for other features.

## 1. Material behavior versus implementation

Input: Support a configurable maximum number of learned MAC addresses per port.

Response: A port has reached its limit and receives a frame from an unknown source MAC address. A: Drop the frame without learning. B: Forward without learning. C: Replace an existing learned address. A is preferable if the goal is access restriction; B may suit a pure learning limit. Which behavior should apply?

Avoid asking about arrays, hash tables, or internal storage unless the user explicitly specifies such constraints.

## 2. Numeric decision

Input: All retries use a fixed interval; the interval is not yet defined.

Response: What retry interval should apply? If it needs to be configurable, that is a separate decision unless already established.

Do not invent arbitrary A/B/C values without a basis.

## 3. Deferral

Input: Skip the resource-exhaustion question.

Response: Deferred: behavior on resource exhaustion remains unresolved. [Next material question in the active section, if any.]

Do not assume rejection, eviction, or silent failure. Include this under Deferred questions, not Deferred requirements.

## 4. Revision and dependencies

Established: Configuration survives reboot. A previously derived requirement restores saved settings after reboot.

Input: Change it: configuration is volatile.

Response: Revised: configuration does not survive reboot. The restoration requirement and persistence model are affected and must be revised. If startup defaults were not established, they remain open. [Ask about defaults only if continuing elaboration and material.]

Do not silently remove unrelated agreed behavior.

## 5. Derivation with gaps

Established: At the MAC learning limit, frames from unknown source MAC addresses are dropped without learning. Limit reduction behavior is open. Recovery after resource exhaustion is explicitly deferred.

Input: Write the requirements.

Response:
- When a port has reached its configured MAC learning limit and receives a frame from an unknown source MAC address, the system shall discard the frame without learning the source MAC address.

Open question: behavior when the configured limit is reduced below the current learned count.

Deferred question: recovery after resource exhaustion.

Do not invent a limit-reduction or recovery requirement. Stop after the requested output.

## 6. Completeness versus readiness

Input: The user postpones an error-handling decision and asks whether the branch is complete.

Response: Not complete: error handling remains deferred. The agreed normal behavior is ready for requirements derivation, but implementation readiness depends on the impact of the unresolved error behavior. Do not mark the branch complete or ask another decision question merely because a gap exists.

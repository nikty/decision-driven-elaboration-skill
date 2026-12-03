# Decision-Driven Elaboration Skills

A collection of Decision-Driven Elaboration Skills family.

## Idea

**Decision-Driven Elaboration** is a skill for systematically defining
product or system functionality through explicit behavioral decisions.

Instead of generating a specification immediately, the skill
identifies important ambiguities and helps resolve them one at a
time. It asks **one question at a time**, presents alternatives and
candidate outcomes, explains their implications, and provides a
recommendation. Agreed decisions are recorded and used throughout the
discussion.

On request, the skill converts agreed decisions into **testable
requirements using EARS syntax** (or some other syntax, see skill
variant below), without inventing behavior that has not been
explicitly defined.

### Breaking Down a Complex Feature (Feature Map)

For larger features, the skill first splits the problem into independent sections (branches) with clear boundaries so decisions don't overlap:

**User:**
> Use @Decision-Driven Elaboration. We need to design a webhook delivery system for our billing platform.

**Assistant:**
> Let's split this into a feature map first so each area has clear ownership:
>
> | # | Branch | Scope | Status |
> |---|---|---|---|
> | 1 | **Event & Subscription Model** | Event types, payload structure, endpoint registration | `not-started` |
> | 2 | **Delivery & Retries** | Dispatch triggers, timeouts, retry backoff, dead-letter handling | `not-started` |
> | 3 | **Security & Verification** | Payload signing, secret rotation, replay protection | `not-started` |
> | 4 | **Observability & Logs** | Delivery history, failure diagnostics, manual replay | `not-started` |
>
> Does this breakdown look right, and which branch should we start with?

Each branch is elaborated separately.


## Skills variants

| Skill name                                                                         | Description                                                                              |
|------------------------------------------------------------------------------------|------------------------------------------------------------------------------------------|
| [decision-driven-elaboration](./decision-driven-elaboration)                       | original minimalistic skill; EARS requirements                                           |
| [decision-driven-elaboration-model](./decision-driven-elaboration-model)           | original + model section in branch template                                              |
| [decision-driven-elaboration-invariants](./decision-driven-elaboration-invariants) | additionally supports requirements in the form of declarative invariant / business rules |
| [decision-driven-elaboration-v2](./decision-driven-elaboration-v2)                 | WIP; bigger experimental rewrite                                                         |


## Usage Example

**User:**
> Use @Decision-Driven Elaboration. I want to design an automatic configuration saving mechanism for a network device.

**Assistant:**
> Let's start with when the configuration should be saved.
>
> **A.** Save every change immediately. Minimal risk of data loss, but more write operations.
>
> **B.** Save changes after a period of inactivity. Fewer write operations, but recent changes may be lost.
>
> **Recommendation:** B, if a short saving delay is acceptable.
>
> Which option do you prefer?

**User:**
> B. Use a 30-second delay.

**Assistant:**
> **Agreed:** The configuration is automatically saved 30 seconds after the last change.
>
> Next question: What should happen if the device reboots before the delay expires?
>
> **A.** Save pending changes before rebooting.
>
> **B.** Reboot without saving pending changes.
>
> **Recommendation:** A, to prevent configuration loss.

**User:**
> A

The discussion continues until all significant behavioral decisions are resolved.

The user can then request a formal specification

**User:**
> Write branch.

**Assistant:**
> Writes Markdown formatted spec according to the template in `references/templates/branch.md`.

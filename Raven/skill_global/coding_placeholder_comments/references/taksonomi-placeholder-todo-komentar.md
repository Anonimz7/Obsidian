# Taxonomy of Placeholders, TODO Markers, and Comments

**Version 2.2 (English).** This revision renames the Context Anchor marker
from `PENTING:` to `VITAL:` at the owner's decision on 2027-01-02, so the
taxonomy is fully English; version 2.1 corrected the retry delay contract.
The classification rules and protected calculation are unchanged. Apply
`coding_placeholder_comments` globally to all coding work unless the user
or the rules of the project being worked on specify otherwise.

The English file at this path in `Raven/skill_global` on the approved
integrated revision is canonical. Treat branch revisions as candidates.
Sync complete packages from a pinned revision and contribute corrections
here. Installed copies are replicas. Git history retains Indonesian v2.

Version 2 was introduced for global use on 2027-01-01.
Version 2 replaces the tax example with a technical webhook example and
adds comment requirements by location, proposition preservation, tool
directives, session-residue anti-patterns, and lifecycle rules for deprecation,
derived comments, and Context Anchor supersession.

## Core Principles

The two main markers in this document point in opposite directions and must not be confused:

- **`PLACEHOLDER:`** — the code below it is **temporary** and is intended
  to be replaced. Reading it means: "this is not final; do not trust it
  as the actual behavior."
- **`VITAL:`** — the code below it is **final and critical**. Reading it
  means: "stop, understand its context, and do not change it without the
  approval specified in the comment."

**A TODO marker is orthogonal**: it identifies work that has not been done
and can be attached to a placeholder or stand alone in working code.
TODO is not a placeholder category.

**A Context Anchor is a context contract**: a comment that binds humans
and AI. Its contents must not be changed, removed, or added to without
understanding the context it describes.

## Diagram

```mermaid
flowchart TD
    A["Placeholders &amp; comments in code"]

    A --> B["Skeleton code"]
    B --> C["Placeholder<br/>(umbrella term)"]
    B --> D["TODO marker<br/>(orthogonal)"]

    C --> C1["Stub / code placeholder<br/>(signal in code)"]
    C --> C2["Comment placeholder<br/>(signal only in comment:<br/>part not filled in)<br/>marker: PLACEHOLDER"]
    C --> C3["Comment logic placeholder<br/>(logic runs, but is temporary)<br/>marker: PLACEHOLDER"]

    D --> D1["attached to a placeholder"]
    D --> D2["standalone"]
    D1 -. attached to .-> C

    A --> E["Documentation/explanatory comments<br/>(not placeholders)"]
    E --> E1["Docstring / contract comment"]
    E --> E2["Inline explanatory comment<br/>(explains meaning)"]
    E --> E3["Tool directive<br/>(suppression + rationale)"]

    A --> G["Context Anchor<br/>(context contract, not a placeholder)"]
    G --> G1["Intent / rationale comment<br/>(why the code is written that way)"]
    G --> G2["Emphasis comment<br/>(critical formula / value)<br/>marker: VITAL"]
    G --> G3["Logic overview<br/>(overall flow of a module/class/function)"]

    A --> F["Anti-pattern"]
    F --> F1["Redundant comment"]
    F --> F2["Incorrect marker"]
    F --> F3["Stale comment<br/>(no longer matches the code)"]
    F --> F4["Context Anchor deleted /<br/>not updated during refactoring"]
    F --> F5["Placeholder without TODO<br/>or allowed into production"]
    F --> F6["VITAL inflation"]
    F --> F7["TODO without an owner /<br/>completion condition"]
    F --> F8["Duplicated rationale<br/>(multiple homes, one becomes stale)"]
    F --> F9["Session residue<br/>(change narration, hedging)"]

    classDef placeholder fill:#e7f1ff,stroke:#3b82f6,color:#000
    classDef context fill:#e8f5e9,stroke:#2e7d32,color:#000
    classDef anti fill:#fdecea,stroke:#c62828,color:#000

    class C,C1,C2,C3 placeholder
    class G,G1,G2,G3 context
    class F,F1,F2,F3,F4,F5,F6,F7,F8,F9 anti
```

> **Color legend:**
> - 🔵 **Blue** — Placeholder (umbrella term + subcategories)
> - 🟢 **Green** — Context Anchor (context contract)
> - 🔴 **Red** — Anti-pattern
> - ⚪ **No color** — general structure

Usage rules (when a marker is required, who may change it, and its
lifecycle) are not drawn as taxonomy nodes; those rules are in the
sections following this diagram.

## Definitions and Decision Rules

| Category | Marker | Identifying characteristics | Code status | Action |
|---|---|---|---|---|
| C1 Stub / code placeholder | signal in code (e.g. `raise NotImplementedError`) | the signature exists, the logic is missing, and the code **fails explicitly** when called | unfinished | may be implemented; do not call from a production path |
| C2 Comment placeholder | `PLACEHOLDER:` | the unfinished status is signaled only in a comment; the code body is empty (`pass`, empty block) | not filled in | may be filled in; dangerous if reachable in production because it fails silently |
| C3 Comment logic placeholder | `PLACEHOLDER:` | the code **runs and produces apparently valid output**, but its logic is temporary | temporary | may be replaced with the actual logic; do not treat it as final behavior |
| D1 Attached TODO | `TODO(owner):` | the TODO sits directly above a placeholder | the work of replacing the placeholder remains undone | complete it according to the stated completion condition |
| D2 Standalone TODO | `TODO(owner):` | a TODO in working code, with no placeholder below it | working, with follow-up work | complete the work without treating the code below as a placeholder |
| E1 Docstring / contract comment | language-specific documentation format | explains the contract: inputs, outputs, side effects, exceptions | follows the code | update whenever the contract changes |
| E2 Inline explanatory comment | no special marker | explains **meaning** not apparent from the code | follows the code | may be edited for clarity; delete it when the meaning is clear from the code |
| E3 Tool directive | the tool's syntax, e.g. `v8 ignore`, `eslint-disable`, `type: ignore`, `noqa` | suppresses a tool check within a specific scope and must include a rationale | follows the suppressed code | use the narrowest possible scope; correct an invalid rationale instead of silently removing it |
| G1 Intent / rationale comment | no special marker | explains **the reason for a decision**: why this approach, why not another approach, its trade-offs | final | do not delete or change its meaning without understanding the rationale |
| G2 Emphasis comment | `VITAL:` | a critical formula, constant, or decision; specifies the rationale and approval authority | final, critical | stop; do not change it without the stated approval |
| G3 Logic overview | no special marker, at the start of a module/class/function | summary of the overall flow, responsibilities, and lifecycle; usually numbered within functions | follows the flow it summarizes | update whenever the flow, responsibilities, or lifecycle change |

### Boundary tests between categories

- **C1 vs C2** — does the code fail explicitly when called?
  Yes: C1. No, the body is empty and the only signal is a comment: C2.
- **C2 vs C3** — does the code produce apparently valid output?
  No output or logic: C2. Output exists but the logic is temporary: C3.
  C3 is the most dangerous because it appears to work.
- **E2 vs G1** — does the comment explain *meaning* (E2) or *the reason
  for a decision* (G1)? "kena = the portion of taxable income (PKP) in this bracket" explains
  meaning. "Calculated per bracket, rather than applying the highest
  rate to all taxable income (PKP)" explains
  a rationale.
- **G1/G3 vs ordinary comments** — G1 and G3 do not use special markers.
  G3 is identified by its position (at the beginning of a module, class,
  or function, summarizing its overall flow and responsibilities).
  G1 is identified by its content (rationale, trade-offs, rejected alternatives,
  decision history). **When in doubt whether a comment is a Context Anchor,
  treat it as a Context Anchor.**
- **Placeholder vs non-placeholder** — has the author stated that this
  code is not final? Without that statement, the code is considered final,
  and any deficiencies found are recorded as a TODO (D2) or bug, not a
  placeholder.

## Comment Requirements by Location

The taxonomy above classifies existing comments. This section defines
when comments must be written so that the completeness of contracts does
not depend on the author's taste. These requirements are selective,
based on consumers and risk, rather than requiring documentation of
every field.

| Location | Required | Do not write |
|---|---|---|
| Public APIs and boundary functions | caller contract: inputs, outputs, side effects, ownership, timing, cancellation, and failures the caller can act on | the function signature repeated in prose |
| Modules and classes | role, responsibilities, dependencies, lifecycle, and non-obvious architecture choices; link to the full rationale at its single home | a catalog of module contents that can be read from its symbol list |
| Internal comments | invariants, race-prone ordering, security boundaries, ownership, and surprising failure behavior | control-flow narration and repetition of the code |
| Failure and recovery | handling owner, containment, committed or uncommitted effects, and cleanup responsibility | claims of safe retry or safe continuation without guarantees that enforce them |
| Tests | non-obvious reasons for fixtures, assertions, platform accommodations, timeouts, isolation, or negative controls | a walkthrough of test steps and an inventory of cases |
| Examples and configuration | access limits, non-obvious loading order, security stance, and potential misuse | narration of entries already shown by the configuration itself |
| Small internal helpers | only when the meaning or rationale is not apparent from the name and body | formal docstrings for the sake of formality |

Performance figures or measured bounds in comments must specify what was
measured, on which version and hardware, and where the record is stored.
A figure without measurement context is an unsupported claim.

## Proposition Preservation, a Single Home for Rationale, and Public Claims

- When editing, shortening, or moving a comment, preserve every relevant
  proposition: actor and action, condition and timing, modality such as
  must, may, and never, negative guarantees and their exceptions, as well
  as ownership, side effects, failure modes, and consequences. Fewer
  words are not an improvement if a factual clause is lost.
- An essential local contract may be repeated at its point of use.
  Its full rationale has one home, and other locations link to it. Copying
  the same rationale in multiple places is anti-pattern F8 because one
  copy will become stale.
- Comments are content that is published together with the code. Do not
  write secrets, personal data, internal hosts or paths, or other
  non-public information in comments. Examples and fixtures use clearly
  synthetic identifiers, such as the domain `example.com`.
- Absolute claim words such as only, never, always, all, anonymous,
  private, and secure are substantive claims. Keep them only when the
  code enforces the claim and tests cover it; otherwise state the scope
  that is actually enforced. Claims that depend on services or policies
  outside the repository must identify their published source.
- Use one term for one concept. Preserve searchable mechanism names
  and meaningful modal or negative emphasis; normalize only decorative
  emphasis.

## Canonical Marker Syntax

Markers are written in uppercase exactly as shown below, at the beginning
of a comment, so they can be searched using grep:

```text
TODO(owner): <concrete work> — <completion condition / trigger>
PLACEHOLDER: <what is still temporary> — <correct replacement>
VITAL: <what is final and critical> — <rationale; who approves changes>
VITAL (insiden YYYY-MM): <decision made after an incident> — <consequence of changing it>
```

Syntax rules:

- `TODO` always has an owner in parentheses: `TODO(dev):`, not `TODO:`.
  The owner is the responsible role or person, not merely the author.
- The variant `VITAL (insiden YYYY-MM):` is the only valid `VITAL`
  variant, for decisions resulting from an incident.
- Other forms are not valid as new markers: `Placeholder:`, `Stub:`,
  `Penting:`, or `TODO` without an owner. A stub (C1) does not require a
  comment marker because its signal is in the code; its accompanying
  comment uses `TODO(owner):` when needed.
- Audit search patterns: `TODO\(`, `PLACEHOLDER:`, `VITAL`.

### Marker scope

- A marker above a code block applies to the block immediately below it,
  until a blank line, a dedent, or the end of the block, whichever
  ends the block first.
- An inline marker at the end of a line applies only to that line.
- G3 applies to the entire function in which it appears.
- A TODO at the very top of a file applies to that file/module and must
  name its target explicitly.
- If scope is unclear from the marker's position, specify its target in
  the marker text.

## Lifecycle

### TODO

- Must specify concrete work, an owner, and a completion condition or
  trigger (e.g. "after credentials become available", "after the module
  has been cleaned up"). A TODO missing any of the three is anti-pattern F7.
- Remove it when the work is completed. A completed TODO that remains
  is a stale comment (F3).

### PLACEHOLDER (C2 and C3)

- **Must be paired with a TODO** that specifies an owner and completion
  condition. A PLACEHOLDER without an accompanying TODO is anti-pattern
  F5: it will be forgotten and treated as final.
- Must identify the correct replacement, not just say "temporary".
- If a placeholder function can be called by other callers, its
  docstring/contract (E1) must also state its temporary status, because
  callers do not read comments in the function body.
- A placeholder must not enter a production path without an explicit,
  recorded decision. A C2 (`pass`) reachable in production must be
  promoted to C1 (explicit failure) or implemented.
- When the actual logic is added, remove the `PLACEHOLDER` marker and
  its accompanying TODO in the same change.

### Stub (C1)

- Preferred over C2 for code that can be reached by callers, because
  it fails explicitly rather than silently.
- `pass` or an empty body is valid as C2 only as long as the function
  is not called from anywhere (skeleton). If an empty body is
  intentionally the final behavior (a no-op), it is not a placeholder:
  document it as a contract in E1.

### VITAL (G2) and Context Anchor (G1, G3)

- Required for critical formulas, important constants, and decisions
  that originated from incidents.
- `VITAL` must specify the rationale, its source or authority
  (regulation, owning team, incident), consequences of changing it, and
  who has authority to approve changes.
- A Context Anchor binds humans and AI: do not change, delete, or add
  to it without understanding its context. Changing code protected by
  a Context Anchor requires updating the anchor in the same change,
  or stating why the anchor still applies.
- `VITAL` is only for genuinely critical matters. Using it for
  ordinary things is marker inflation (F6): if everything is important,
  nothing is important, and the marker stops working.
- A Context Anchor is removed only when its context genuinely no
  longer applies and its removal is approved by the authority specified
  in the anchor.

### Tool directives and empty catches

- A tool directive (E3) must include a rationale identifying the
  invariant or contract that justifies it, with the narrowest possible
  scope, ideally one line or expression. Correct a rationale that is no
  longer true or remove the directive; do not remove the rationale alone.
- An empty `catch` or `except` that discards failures is valid only
  when every discarded failure leaves the owner's state valid and no
  caller can act on it. The `try` block contains only one statement,
  the binding name identifies the expected failure, and a comment inside
  the `catch` block explains why discarding it is safe. Comments such
  as `// ignore` or `// expected` merely repeat the empty block and
  do not satisfy this rule.
- If only some failures can be safely discarded, catch explicitly,
  test the failure type, and rethrow the others.

### Deprecation and breaking changes

- A deprecation marker must identify its replacement. If removal is
  planned, also name the remaining callers and the removal condition,
  with the same discipline as a TODO.
- Changes observable by external consumers, such as APIs, stored formats,
  configuration, or persistent error names, are recorded when the
  change is made rather than deferred until release preparation.
  The record identifies old behavior, new behavior, affected parties,
  migration steps, and how to verify that the migration succeeded.

### Derived and generated comments

- Generated comments, catalogs, snapshots, and documentation are
  derived artifacts. Edit their owning source, then regenerate the
  derived artifacts in the same change. Do not manually edit generated
  output.
- If a generator extracts a summary from the owning prose, an extracted
  sentence must stand on its own on the generated surface.

### Context Anchor supersession

- A Context Anchor superseded by a new decision is not left to accumulate.
  Classify it as still active when its rationale continues to govern
  future decisions, archived when its history is worth preserving but
  no longer guides work, or deleted when it merely records a mechanical
  change and does not prevent a tempting mistake.
- A rejected alternative is retained only while it remains a tempting
  mistake and the anchor explains why it was rejected.

## Conflict Rules

- **`VITAL` takes precedence over TODO and PLACEHOLDER.** A TODO that
  asks for a change to code marked `VITAL` does not grant permission
  to change it; stop and ask for approval from the specified authority.
- A PLACEHOLDER inside a `VITAL` block means that part is temporary
  within a final context: replace the placeholder but respect the
  limits established by `VITAL`.
- If a marker contradicts the actual code (e.g. `PLACEHOLDER` on logic
  that is already final, or a TODO for work already completed), the
  marker is stale (F2/F3). Verify reality first, then fix the marker;
  do not follow an incorrect marker.

## Other Markers (FIXME, HACK, NOTE, and Similar)

Do not introduce new markers outside this taxonomy. When editing code
that contains them, map them to this taxonomy; do not rewrite an entire
file just to map its markers.

| Legacy marker | Meaning | Mapping |
|---|---|---|
| `FIXME` | a known bug in code that should be final | not a placeholder; convert it to a bug-fixing `TODO(owner):` |
| `HACK` | a temporary workaround that runs | C3: `PLACEHOLDER:` + accompanying TODO |
| `NOTE` | explanatory note | E2 if it explains meaning; G1 if it explains the reason for a decision |
| `XXX` | unclear | clarify its intent, then map it; do not carry it forward |
| `WARNING` | warning | G2 `VITAL:` if final and critical; otherwise E2/G1 |

## Cross-Language Equivalents

The examples in this document use Python, but the taxonomy applies generally.

| Concept | Python | Kotlin | JavaScript / TypeScript |
|---|---|---|---|
| Stub (C1) | `raise NotImplementedError("...")` | `TODO("...")` — built-in function that throws `NotImplementedError`; this is a stub in code, not a TODO marker in a comment | `throw new Error("... not implemented")` |
| Comment placeholder (C2) | `pass` + `PLACEHOLDER:` | empty body / `Unit` + `PLACEHOLDER:` | empty body + `PLACEHOLDER:` |
| Contract (E1) | docstring | KDoc | JSDoc / TSDoc |
| Comment marker | `# TODO(owner): ...` | `// TODO(owner): ...` | `// TODO(owner): ...` |

## Usage Examples

> **Note:** text in parentheses such as `(C1: ...)` is only an annotation
> to match the code with the diagram. **Do not write it in actual code.**
> All numbers in this example are technical example values, not the
> rules of any service.

```python
import time
from collections.abc import Callable

# TODO(dev): rename this module to webhook_retry.py after it has been cleaned up
# TODO(dev): add unit tests for all functions below
# (D2: standalone TODO marker, not attached to a placeholder)

# VITAL: limit on resend attempts for one event.
# Raising it prolongs the retry storm when the receiver is down;
# do not change it without approval from the service owner.
# (G2: emphasis comment on an important constant — Context Anchor)
MAKS_PERCOBAAN = 5

JEDA_DASAR_DETIK = 1.0
JEDA_MAKS_DETIK = 60.0


def hitung_jeda_retry(percobaan: int, faktor_acak: float) -> float:
    """
    Calculate the delay before the next send attempt.

    :param percobaan: number of the attempt that just failed, starting at 0
    :param faktor_acak: caller-supplied jitter multiplier in [0.5, 1.5].
        The caller is responsible for this range. The function does not validate it.
    :return: delay in seconds after multiplying the base delay by faktor_acak.
        JEDA_MAKS_DETIK caps the base at 60 seconds before jitter. With a
        multiplier in the stated range, the result can reach at most 90 seconds.
    """
    # VITAL (insiden 2026-11):
    # The JEDA_MAKS_DETIK cap is applied before jitter, not after it.
    # Applying the cap after jitter once caused thousands of senders to
    # wake up in the same second and bring down a receiver that had just recovered.
    # Do not change this without approval from the service owner.
    # (G2: emphasis comment on a decision resulting from an incident —
    #  Context Anchor)
    jeda_eksponensial = min(
        JEDA_MAKS_DETIK,
        JEDA_DASAR_DETIK * (2**percobaan),
    )
    return jeda_eksponensial * faktor_acak


def kirim_webhook(
    url: str,
    payload: bytes,
    kunci_idempotensi: str,
    pengirim: Callable[[str, bytes, str], int],
    tidur: Callable[[float], None] = time.sleep,
) -> bool:
    """
    Send one webhook event with retries for temporary failures.

    Contract:
    - A 2xx status means delivery succeeded and the function returns True.
    - A 4xx status other than 429 is a permanent failure: do not retry.
    - A 429 status, 5xx status, or exception from the sender is retried up to
      MAKS_PERCOBAAN, then the function returns False.
    - This function does not store events; storage is the caller's responsibility.

    :param url: address of the webhook receiver
    :param payload: event body already serialized by the caller
    :param kunci_idempotensi: stable key belonging to this event
    :param pengirim: one-shot sending function, returning an HTTP status
    :param tidur: function that waits between attempts, replaceable during tests
    :return: True if the receiver acknowledges the event, False if the function gives up
    """
    # This function sends a webhook using the following flow:
    # 1. Attempt delivery using the event's idempotency key
    # 2. Stop on success or permanent failure
    # 3. Wait for the retry delay, then try again up to the attempt limit
    # (G3: function-level logic overview — Context Anchor)

    # TODO(dev): validate the destination URL (scheme and host) — not handled yet
    # (D2: standalone TODO marker — this function already works,
    #  so it is not a placeholder)

    batas_waktu = time.monotonic() + 300
    # batas_waktu uses a monotonic clock, not a wall clock, so system
    # clock changes do not lengthen or shorten the retry window.
    # (E2: inline explanatory comment — explains the meaning of the clock choice,
    #  rather than repeating the code)

    for percobaan in range(MAKS_PERCOBAAN):
        try:
            # The same idempotency key is used for every attempt,
            # rather than being regenerated for each attempt, so the receiver
            # can recognize resends and not process the event twice.
            # (G1: intent/rationale comment — Context Anchor)
            status = pengirim(url, payload, kunci_idempotensi)
        except OSError:
            status = 503

        if 200 <= status < 300:
            return True
        if 400 <= status < 500 and status != 429:
            return False
        if percobaan == MAKS_PERCOBAAN - 1:
            return False
        if time.monotonic() >= batas_waktu:
            return False

        tidur(hitung_jeda_retry(percobaan, faktor_acak=1.0))

    return False


_kunci_terkirim: set[str] = set()


def sudah_pernah_dikirim(kunci_idempotensi: str) -> bool:
    """
    Check whether an event with this key has already been sent.

    PLACEHOLDER: for now, this check only looks at the current process's memory;
    do not use it as a guarantee against duplicate delivery across processes.

    :param kunci_idempotensi: stable key belonging to the event
    :return: True if the key is recorded in this process
    """
    # TODO(dev): replace the in-memory set with shared storage after
    # event storage becomes available
    # (D1: TODO marker attached to the placeholder below)
    #
    # PLACEHOLDER: temporary deduplication in process memory —
    # the correct replacement is shared storage across processes,
    # because a restart or another process cannot see this set.
    # (C3: comment logic placeholder — code runs and produces
    #  an apparently valid answer, but the logic is temporary)
    return kunci_idempotensi in _kunci_terkirim


def ekspor_metrik(nama: str, nilai: float) -> None:
    # TODO(dev): connect to the metrics collector after its endpoint becomes available
    # (D1: TODO marker attached to the placeholder below)
    #
    # PLACEHOLDER: metric export is not yet implemented —
    # this function must eventually send the name and value to the metrics collector.
    # (C2: comment placeholder — unfinished status is signaled only in a comment;
    #  valid only as long as this function is not called from a production path)
    pass


def tandatangani_payload(payload: bytes, rahasia: bytes) -> str:
    # TODO(dev): implement signing after the provider's scheme is final
    # (D1: TODO marker attached to the stub below)
    # (C1: stub / code placeholder — unfinished status is signaled in code,
    #  namely NotImplementedError)
    raise NotImplementedError("tandatangani_payload is not implemented")
```

## Incorrect Examples (Anti-patterns)

> This block is only a comparison using **illustrative snippets**,
> not runnable code, and **not part of the reference code above**.

```python
# --- F1: redundant comment (repeats the code) ---

# INCORRECT (F1):
jeda = min(JEDA_MAKS_DETIK, JEDA_DASAR_DETIK * (2**percobaan))  # take the smaller value

# CORRECT (E2: inline explanatory — explains meaning not visible in the code):
jeda = min(JEDA_MAKS_DETIK, JEDA_DASAR_DETIK * (2**percobaan))
# the delay here does not yet include jitter; the cap must precede jitter.


# --- F2: incorrect marker ---

# INCORRECT (F2: PLACEHOLDER used on logic that is already final):
# PLACEHOLDER: base delay cap of 60 seconds before jitter
JEDA_MAKS_DETIK = 60.0
# ↑ Reading "PLACEHOLDER" makes people think this limit is still temporary,
#   when in fact it is final and raising it risks a retry storm.

# CORRECT (G2: emphasis comment — final, critical, do not change arbitrarily):
# VITAL: base delay cap of 60 seconds before jitter; do not raise it without
# approval from the service owner.
JEDA_MAKS_DETIK = 60.0

# INCORRECT (F2: VITAL used on logic that is still temporary):
# VITAL: deduplication uses a set in process memory
return kunci_idempotensi in _kunci_terkirim
# ↑ Reading "VITAL" makes people think this deduplication is already final,
#   when in fact it disappears upon restart and is invisible to other processes.

# CORRECT (C3: comment logic placeholder — the logic below is temporary):
# PLACEHOLDER: temporary deduplication in process memory, to be replaced by
# shared storage across processes.
return kunci_idempotensi in _kunci_terkirim


# --- F3: stale comment ---

# INCORRECT (F3: after editing, the comment no longer matches the code):
# Permanent failures are retried up to the attempt limit
if 400 <= status < 500 and status != 429:
    return False
# ↑ The comment describes the old behavior; the code now stops.
#   A stale comment is more dangerous than no comment.

# CORRECT: update the comment in the same change as the code,
# or remove it if the behavior is already clear from the code.


# --- F5 + F7: placeholder without TODO, TODO without an owner ---

# INCORRECT (F5: PLACEHOLDER without an accompanying TODO — it will be forgotten):
# PLACEHOLDER: temporary deduplication in process memory
return kunci_idempotensi in _kunci_terkirim

# INCORRECT (F7: TODO without an owner and completion condition):
# TODO: fix this later

# CORRECT (D1 + C3, complete with an owner and completion condition):
# TODO(dev): replace the in-memory set with shared storage after
# event storage becomes available
# PLACEHOLDER: temporary deduplication in process memory, to be replaced by
# shared storage across processes.
return kunci_idempotensi in _kunci_terkirim
```

Other anti-patterns not illustrated above:

- **F4** — deleting a Context Anchor during refactoring because "the
  comment is too long", or changing the retry flow without updating its G3.
- **F6** — assigning `VITAL:` to ordinary things (variable names,
  log formats) until readers ignore the marker.
- **F8** — copying the same rationale to multiple locations until one
  copy becomes stale. A local contract may be repeated; the full rationale
  has one home and is linked from elsewhere.
- **F9** — session residue: comments narrating a writing session, PR,
  review, or change ("previously", "now no longer", "decision 7"),
  and unmarked hedging ("probably fine", "should be enough"). Rewrite
  these as the present state that a reader at HEAD can verify;
  elevate deferrals to `TODO(owner):`. Retain references that resolve
  at HEAD, such as issues and `TODO(name):`.

## Category Mapping

| Category | Representation in this example |
|---|---|
| C1 stub | `tandatangani_payload` throws `NotImplementedError` |
| C2 comment placeholder | `ekspor_metrik` has a `pass` body |
| C3 logic placeholder | in-memory set deduplication in `sudah_pernah_dikirim` |
| D1 attached TODO | TODOs above the three placeholders above |
| D2 standalone TODO | rename module, unit tests, URL validation |
| E1 contract | docstrings of `kirim_webhook` and `hitung_jeda_retry` |
| E2 inline explanatory | rationale for using a monotonic clock for the deadline |
| G1 intent/rationale | idempotency key remains stable across attempts |
| G2 emphasis `VITAL:` | `MAKS_PERCOBAAN` and the cap before jitter |
| G3 overview | three-step flow at the beginning of `kirim_webhook` |

## Checklist Before Finishing a Code Edit

- [ ] Every new `PLACEHOLDER:` has an accompanying TODO containing an
      owner, completion condition, and correct replacement.
- [ ] Every new TODO has an owner and concrete work; TODOs whose work is
      completed have been removed.
- [ ] No new placeholder can be reached from a production path without
      an explicit decision; any reachable C2 has been promoted to C1 or
      implemented.
- [ ] Context Anchors in the edited code remain intact, or have been
      updated in the same change with a clear rationale.
- [ ] Code marked `VITAL:` has not been changed without approval from
      the authority specified in its comment.
- [ ] Docstrings/contracts (E1) and function-level overviews (G3) still
      match the behavior of the code after editing.
- [ ] No new marker falls outside the canonical syntax (`FIXME`, `HACK`,
      `Placeholder:`, `TODO` without an owner).
- [ ] Perform a quick audit of touched files: search for `TODO\(`,
      `PLACEHOLDER:`, and `VITAL`, and ensure each remains correct.
- [ ] Required contracts by location are written: public APIs, boundary
      functions, modules/classes, internal invariants, failures, and non-obvious
      tests; small helpers do not have docstrings merely for formality.
- [ ] Shortening comments has not lost propositions: actors, conditions,
      modality, negative guarantees, exceptions, ownership, and
      consequences remain intact.
- [ ] Every tool directive and empty catch has a valid rationale with
      the narrowest possible scope.
- [ ] There is no session residue, unmarked hedging, duplicated rationale,
      absolute claim without enforcement and tests, or non-public information
      in comments and examples.
- [ ] Deprecations identify replacements and removal conditions; derived
      comments are regenerated from their owning sources, not manually edited.

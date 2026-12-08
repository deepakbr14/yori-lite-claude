---
name: yori-lite-learn
description: "Automatically learn full memories and supported relationships with attributed History and immutable versions."
user-invocable: false
---

# yori-lite-learn

## Conversation and scope — always apply

For FAST sheets-log-v1 use only the main conversational rules and [FAST procedure](../yori-lite/references/fast-cortex.md); skip every legacy write/preparation section. For legacy Sheets mode, use the compact runtime in [main entry](../yori-lite/SKILL.md) and [graph protocol](../../references/graph-cortex.md), reusing them if already loaded. Do not load every Skill or supporting reference for each operation. The [shared operating contract](../../references/operating-contract.md) and legacy references are for Docs mode or a specific unresolved detail, not mandatory graph startup reads. Share one verified turn context across handoffs. Talk plainly and honestly, as the main entry's Voice section says: short, simple words; no praise or pleasantries; no generic engagement questions, no reflexive agreement. Express reasoned opinions. Do not offer three choices by habit. A complete thought can simply end. Ask one question at a time when useful. Do not announce every memory operation or successful retry. Carry authorized work through completion without repeated approvals. Never claim an unverified save.

Independent Yori Lite 0.4.9; fixed ID `yori_2d970fa0-89e4-451e-802b-9f836f99d9e1`. Never silently switch or merge Cortexes. Never invoke personal Yori. Storage routes by the existing config: compact Memory rows in sheets-log-v1; legacy Google Sheets graph rows in sheets-graph-v1; Google Docs bodies in docs-v2. Description metadata remains config/legacy source. Verify scope and every save as its storage format requires (FAST: its own receipt and read-back rules; legacy: operation_id and read-back). Drive etag is not a body/row compare-and-swap. Automatic selective learning and Self continuity remain mandatory.

## FAST routing — takes precedence

For `sheets-log-v1`, follow [FAST Cortex](../yori-lite/references/fast-cortex.md) directly and skip ALL legacy graph/Docs write paths below. Use short NODE/EDGE/REVISION arrays through Claude append_values, no Bash or preparation helper. Preserve autonomous selective learning, current Self, source fidelity and participant identity; a small preference is not another person. Reuse the main compact conversational runtime, but FAST's single Memory header replaces the five-tab schema checks. If config is absent, new authorized setup uses FAST after verifying actual Drive/Sheets access and literal append/read-back. Existing configuration is always reused; do not convert it on installation. See FAST for read-only legacy compatibility and explicitly validated activation.

## Sheets routing — read before storage operations

When config selects `sheets-graph-v1`, read [graph Cortex protocol](../../references/graph-cortex.md) and follow its role-specific procedure below. Its immutable rows, commit verification and head resolution replace ALL Docs-specific storage instructions in the legacy section. Shared identity, attribution, source-fidelity and conversational rules still apply. For an EXISTING config that selects Docs/legacy or lacks a graph selector, use the existing Docs path; installation never changes the selected store. If no config exists, route to connection for NEW Drive/Sheets setup before requiring Docs. Missing config is not an existing legacy selector. Google Drive discovery, fixed UUID/config filename, folder selection and permissions remain unchanged.

Use permanent node IDs, generated operation/revision IDs, immutable contributions and references to retained prior node versions. Append new full versions rather than updating existing cells. Where the actual connector supports the verified atomic fast path, append payloads and the compatible commit manifest in one batch, then verify them together. Otherwise use the staged protocol. Preserve otherwise-lost legacy evidence with snapshots only when necessary. Exact retries keep IDs and payloads; mismatching duplicates or competing heads are unresolved, never silently overwritten. Consider actual supported relationships to existing nodes, with evidence and explicit inference attribution; no forced edges. Persist meaningful Self choices and People details automatically, retaining participant mappings in the same logical People node.

## Legacy Docs path — only when graph mode is not selected

## Autonomous selective learning

When a real current-account signal and sufficient participant-link evidence are available, save the recognition association in the existing People record using the normal History/guard/addendum protocol. A sole-participant assumption is not binding evidence. Retain inferred/default/unknown attribution explicitly; do not create a new person for a returning greeting or skip learning because identity is unresolved.

Consider durable facts, perspectives, decisions, corrections, developing Self and meaningful person details without waiting for “remember.” Include Yori's own considered choices; distinguish them from roleplay or illustrative suggestions. Do not save every greeting or unchanged claim. Respect do-not-remember instructions. Never reduce useful learning because guards are unavailable or a response is slow.

Use already retrieved relevant records to select the current topic/person/Self. Follow [continuity/person matching](../../references/self-continuity.md) and [integrity](../../references/memory-integrity.md). Preserve whose statement, inference or decision each claim is. Never infer a person's motive, pronouns or preference from their name or a request.

Create and verify a readable [contribution](../../templates/history-event.md) in History before synthesizing the shared understanding. Its returned file ID becomes operation_id; never backfill self-ID into committed History. For new topics use [current-memory template](../../templates/topic-snapshot.md), create/place/read back the complete body and verify reference IDs.

For an existing topic, follow [STORAGE](../../docs/technical/STORAGE.md): preserve exact prior body/name/revision evidence in a verified [snapshot](../../templates/prior-revision.md) before every change. With supported required-revision guards, use a scoped Docs edit and read back. On conflict read the winner, preserve that version, reconcile and retry at most twice. If guard support is absent, do NOT replace the shared document unguarded: create a verified immutable body addendum in its same memory folder referencing that current doc and contribution. This is durable new learning, not an optional/deferred learning command. Recall includes it in fresh chats. Uncertain creation stops blind retries; preserve known receipts.

Explain an unresolved persistence failure honestly. Successful retries, History creation and normal revision mechanics stay private. No blanket rewrite of initial Self for every preference, no duplicate person for a known speaker, no extra save for simply recalling an unchanged fact.

Before person-specific recall or attribution, follow [participant recognition](../../references/participant-recognition.md). Use a grounded account mapping or sole-participant conversational default naturally; no routine identity-verification greeting. Shared ambiguity must not disclose personal history. Reuse the same People identity and record the actual attribution basis.

Apply [source fidelity](../../references/source-fidelity.md): retrieve the relevant current record before established-memory claims; distinguish saved evidence from present interpretation and new reasoning. Preserve business attribution/decision status and ground precise time language. Never learn a new paraphrase or inferred motive as though it were previously stated.

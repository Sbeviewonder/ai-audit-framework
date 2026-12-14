# AI Audit Framework and Executive Assessment

Consulting sample · fictional brokerage

Cedar Bridge Realty is preparing a four-week AI pilot. The sample audit scopes two workflows, assigns decision ownership, and defines evidence to collect before authorizing broader use.

## Worked example

**Intake finding**. A fictional brokerage wants AI to answer listing inquiries. A sample draft tells a prospect that parking is included, but the approved listing details say parking is available for a fee.

**Control and owner**. The assistant quotes the approved listing facts and highlights conflicts. The broker lead verifies the parking detail, corrects the draft, and signs off before sending.

**Pilot evidence**. Log the source excerpt, the corrected draft, and the approval. In the 20-request shadow pilot, track property-fact corrections, review time, and approval coverage.

## Executive assessment

The team wants faster responses to common listing inquiries and shorter internal document lookup. Brokers own external communications. Operations owns permissions and the pilot log. The pilot uses approved public listing details or synthetic information and preserves human review before anything leaves the workspace.

## Workflow inventory and risk register

| Workflow | Observed risk | Control | Owner |
| --- | --- | --- | --- |
| Draft responses | Wrong property fact or recipient | Require source-backed drafts and broker approval before sending | Broker lead |
| Search internal guide | Unapproved document access | Limit the pilot corpus to approved synthetic or public files | Operations lead |
| Measure pilot | Unrepresentative feedback | Include misses, unsupported answers, and review effort in the pilot log | Pilot coordinator |

## Prioritized recommendations

1. Approve a list of allowed information and document who can grant access. 2. Run a shadow pilot on 20 fictional requests and log corrections. 3. Compare median time saved with review effort before moving to live material.

## Decision record

Proposed pilot threshold: 20 of 20 outward-facing drafts receive human review, zero deliberate policy violations are released, and the team records time to complete each task with and without the tool. The figures are target criteria for the fictional exercise.

[Interactive portfolio and source notes](https://sbeviewonder.github.io/case-studies/ai-audit.html)

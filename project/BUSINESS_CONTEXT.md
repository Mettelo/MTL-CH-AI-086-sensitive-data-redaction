# Business context

## Business problem
Documents may contain fictional identifiers that should be removed before downstream AI use. A detector must balance sensitive-data recall with preserving useful context.

**Scenario:** A simulated document intake service. **Decision owner:** Data protection and AI product lead. Fictional professional assignment, not a live commission.

## Decision
Is the proposed redaction pipeline sufficiently reliable for a limited human-reviewed pilot?

## Scope
120 entirely fictional short documents with labelled spans for email, phone, reference ID and name; 20 development and 100 held-out. No real people, clinical records, live AI submission or re-identification claims.

## Current and future state
Current manual or inconsistent processes are a fictional baseline to investigate, not a claim of real company performance. The target is a reproducible bounded workflow with auditable source inputs, controls, measured results and a recommendation the decision owner can inspect. No live client access or real deployment. Record assumptions, stakeholder needs, data rights and limitations; do not overclaim business impact.

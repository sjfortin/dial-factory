# FACTORY-MODELS: Reduce worker overhead

Objective: Use smallest tier for routine Dial workers per user request

Route: TRIAGE → BUILDING → REVIEWING → BUILDING → REVIEWING → VERIFYING → READY_FOR_HANDOFF

Agents: Triage /root/tri (gpt-6-luna/medium), Implement /root/build (gpt-6-luna/medium), Implement /root/resume (gpt-6-luna/medium), Review /root/review (gpt-6-luna/medium), Implement /root/resume (gpt-6-luna/medium), Review /root/review (gpt-6-luna/medium), Verify /root/verify (gpt-6-luna/low)

Interventions:
None

Review findings:
- {'impact': 'The change removes the only recorded higher-reasoning bootstrap exception and leaves the README with no exception guidance. This conflicts with the repository AGENTS.md instruction that the approved model policy and bootstrap exception are in both files, so a Foreman following current guidance may dispatch bootstrap Implement work at medium reasoning.', 'location': 'factory/factory.json:7 and factory/README.md:3', 'requested_change': 'Preserve an explicit bootstrap-specific reasoning override in factory.json and document how the Foreman applies it in factory/README.md, while keeping the routine Implement default at gpt-6-luna/medium; add or adjust a policy test to cover the exception.', 'severity': 'major'}

Result: **PASS** — Five Luna workers. Bootstrap exception restored after review. 14 tests passed. Verify directly recorded its report in error, Foreman checked existing record.

Candidate: c4fc5beb2de9429fb20a101b568332ad97a37f2c

Cost/usage: unavailable; collaboration harness does not expose per-worker usage or billing.
Cycle time: 491 seconds; human wait: 0 seconds.

What worked: recorded reports and gates.

What failed or remains blocked: No known acceptance failure.

Improvements: review intervention records and propose changes under factory/improvements/.

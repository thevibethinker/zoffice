# Zo2Zo Capability

**Status:** active

Interoffice communication layer enabling trust verification between Zo instances, parent escalation protocol, skill bundle reception, and deterministic transfer safety for exported offices.

## Role in the product

This directory is the canonical in-package home for Zoffice transfer behavior. For exported offices, it supersedes older substrate-first explanations. Transfer concepts that survive from substrate now belong here conceptually, and where needed operationally.

## Components

- `trust/registry.py` — Trust verification against security.yaml
- `protocols/parent_link.py` — Parent escalation protocol
- `protocols/skill_receiver.py` — Skill bundle validation and (dry-run) install
- `sanitizer.py` — Deterministic prompt-injection / secret-redaction guard for Zo2Zo messages and envelopes
- `config.yaml` — Parent instance, escalation timeout, skill settings

## API Surface

### Trust Registry

```python
from Zoffice.capabilities.zo2zo.trust.registry import verify_trust, list_trusted

result = verify_trust("instance.zo.computer") -> {"trusted": bool, "level": str, "instance": str}
instances = list_trusted() -> list[str]
```

### Parent Link

```python
from Zoffice.capabilities.zo2zo.protocols.parent_link import prepare_escalation, parse_response

req = prepare_escalation(summary, context=None, options=None) -> EscalationRequest dict
resolution = parse_response(text) -> dict
```

### Skill Receiver

```python
from Zoffice.capabilities.zo2zo.protocols.skill_receiver import validate_bundle, install_bundle

result = validate_bundle(bundle) -> {"valid": bool, "issues": list}
result = install_bundle(bundle, dry_run=True) -> InstallResult dict
```

### Transfer Sanitizer

```python
from Zoffice.capabilities.zo2zo.sanitizer import sanitize_message, sanitize_envelope, embed_canary, build_guarded_prompt, guard_output

result = sanitize_message("incoming zo2zo payload", source="relay")
env = sanitize_envelope('{"source":"office","task":"sync","requested_actions":["read"]}')
```

## What survives from substrate

The following substrate ideas survive here:
- relay-oriented inter-office transfer model
- deterministic sanitizer pattern for inter-office payloads
- safe skill/package receipt as a governed capability

The following do **not** define the product shell anymore:
- substrate repository layout
- substrate-specific duplicate release folders
- consultancy-first deployment narrative

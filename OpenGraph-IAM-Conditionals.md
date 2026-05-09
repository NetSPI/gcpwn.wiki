# OpenGraph - IAM Conditionals

## Status

Coming soon.

## Current Behavior

GCPwn currently supports the `--cond-eval` flag in pass-through mode for OpenGraph generation.

In practice, this means:

- conditional evaluation is not yet doing full policy-conditional pruning
- condition-aware edge narrowing is not yet fully modeled in output

## What Will Be Documented Here

- how conditional IAM expressions will affect edge emission
- expected graph differences when conditionals are enabled
- troubleshooting guidance for conditional path mismatches

For now, see:

- [OpenGraph Overview and Usage](OpenGraph-Overview-and-Usage)
- [OpenGraph - Inheritance & Include-All](OpenGraph-Inheritance-and-Include-All)

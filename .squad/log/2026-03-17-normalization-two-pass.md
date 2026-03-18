# Session Log: Two-Pass Normalization Implementation

**Date:** 2026-03-17  
**Event Type:** Feature Deployment  
**Stage:** Pipeline Configuration  

## Summary

Two-pass normalization implemented across Shannon (conversations) and Faraday (documents) agents. Pipeline manifest updated to split `input_routing` into `normalization_r1` (provisional) and `normalization_r2` (refined final output). Agents now self-revise with full context visibility.

## Changes

- **Pipeline stages:** input_routing → normalization_r1 + normalization_r2
- **Shannon charter:** Added two-pass process flow, updated I/O
- **Faraday charter:** Added two-pass process flow, updated I/O
- **Routing rules:** Self-revision boundary exception documented
- **Schema:** No changes required (r1 uses existing normalized-input.schema.json)

## Impact

Normalization quality improves for complex inputs. One additional LLM invocation per input. Downstream members (Hawking onward) unaffected.

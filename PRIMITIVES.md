# PRIMITIVES.md — hummbl-rubric-templates

**Version:** v0.1

This document lists the modules and primitives in hummbl-rubric-templates.

## Modules

schema/, templates/, presets/, examples/, tools/, docs/

## Description

Reusable evaluation rubric templates for HUMMBL governance and analysis contexts. Three-layer architecture with hard gates, weighted dimensions, and validation notes.

## Technology

Python 3.11+, YAML templates, JSON schema

## Architecture

The repository is organized around its core modules. Each module is independently
importable and follows HUMMBL governance conventions.

## Integration Points

- **hummbl-governance** — Governance runtime and primitives
- **hummbl-research** — Mental model framework (where applicable)
- **HUMMBL Repo Standard** — Canonical governance standard

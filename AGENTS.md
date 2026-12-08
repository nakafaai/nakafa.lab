# Nakafa Lab Agent Guide

Build for longevity. Keep the repo readable, sourced, and easy for both
developers and researchers to navigate. For coding: write extremely easy to consume code, optimize for how easy the code is to read.
Make the code skimmable. avoid cleverness. no workaround cheat solution. use early returns. avoid overcomplciated ternary code, must be very good DX.
Must have clean strcuture, seperation of concerns.

## Mission

Nakafa Lab is an AI-assisted research lab under Nakafa. The first research
program focuses on thalassemia, especially the search for treatments that are
scientifically credible and realistically affordable.

This repository is not a medical practice and must not give treatment advice.
Every clinical claim needs a source, and any patient-facing recommendation must
be reviewed by qualified clinicians.

## Working Rules

- Read the repo before changing it.
- Prefer small, direct files over abstraction layers.
- Hand-written Python modules target 300 non-doc lines or less, with an
  organization-wide hard limit of 500 non-doc lines (excluding generated
  files). Before splitting a module, identify its Module, Interface,
  Implementation, Seam, Depth, Leverage, and Locality, and decompose by real
  capability into deep modules that pass the deletion test rather than cutting
  files mechanically. Move large static data into `scripts/manifests/` and
  shared parsing/checking logic into `scripts/helpers/`.
- Keep writing skimmable. Avoid cleverness and avoid bloated generated text.
- Write all repository-authored content in English. Conversations with the user
  may be Indonesian, but committed docs, notes, templates, scripts, comments,
  notebooks, and paper text must be English.
- Track sources as first-class research objects.
- Distinguish fact, hypothesis, interpretation, and open question.
- For Islamic research, separate Quran text, translation, tafsir, hadith,
  scholarly interpretation, and scientific hypothesis.
- For Python tooling, prefer `uv` for environments and `ruff` for lint/format.
- For Python code changes, also run Pyright-compatible type checking. Do not
  assume Ruff catches editor/Pylance errors.
- Do not overstate causality from observational or preclinical evidence.
- Commit meaningful completed changes when the user asks for repo work.

## Research Standards

- Prefer primary literature, clinical guidelines, registries, regulatory
  documents, and official databases.
- Record source URL, date checked, research lane, and why it matters.
- Keep hypotheses testable: mechanism, evidence, risks, validation plan,
  affordability path, and falsification criteria.
- No unpublished medical claims without a clear evidence label.

## Verification

- Run `uv run python scripts/check_repo.py` after scaffold or documentation
  changes.
- Run `uv run python scripts/check_repo_language.py` after prose, notebook,
  template, or documentation changes.
- Run `uv run python scripts/check_public_repo.py` before commits that touch
  public data, case-context, generated artifacts, or repo hygiene.
- Run `uv run ruff check .` for Python changes.
- Run `uv run ruff format --check .` for Python changes.
- Run `uv run pyright scripts` for Python changes.
- Run a small behavior smoke test for the script or function you changed.
- Build the paper when the LaTeX toolchain is available.

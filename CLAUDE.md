# CLAUDE.md

This file provides guidance to Claude Code (claude.ai/code) when working with code in this repository.

## Project Overview

**Scenario2Test-QA-Agent** is a QA tool that reads plain-English scenarios and generates clean, structured test cases. No fluff, no ceremony — just solid QA output.

## Current State

This is a greenfield project. As of the initial commit, the repository contains only a README. No implementation language, framework, build system, or test runner has been chosen yet.

When implementation begins:
- Update this file with build, lint, and test commands
- Document the chosen language/framework and project structure
- Add conventions for how scenarios are parsed and test cases are structured

## Intended Behavior

The core loop is: **plain-English scenario in → structured test cases out**. When implementing, the key design decisions will be:

1. How scenarios are ingested (file, stdin, API call, etc.)
2. What "structured test case" means as an output format (JSON, Gherkin, markdown table, etc.)
3. Whether the agent uses an LLM API, rule-based parsing, or a combination

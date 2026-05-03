# Multinex Skill: Master Technician ⚙️

[![NPM Version](https://img.shields.io/npm/v/@multinex/skill-master-technician.svg)](https://npmjs.com/package/@multinex/skill-master-technician)
[![License: MIT](https://img.shields.io/badge/License-MIT-gold.svg)](https://opensource.org/licenses/MIT)

**Deep structural repair and benchmark agent that resolves gaps from the Autonomous QA Inspector.**

This repository contains the official Multinex AI "Skill" configuration for the Master Technician Agent (Agent 2 in the CI/CD Pipeline). It is designed to be injected into an LLM's context window to equip it with the ability to perform complex architectural changes, structural repairs, and benchmark validation across a codebase.

## Quick Start

To equip your AI agent with this skill, instruct your LLM to read the `SKILL.md` file, or install the package:

```bash
npm install @multinex/skill-master-technician
```

Then in your agent setup:
```typescript
import fs from 'fs';
import path from 'path';

// Load the skill instructions into the system prompt
const techSkill = fs.readFileSync(
  path.resolve('./node_modules/@multinex/skill-master-technician/SKILL.md'), 
  'utf-8'
);

const systemPrompt = `You are an AI Agent. Adopt the following skill:\n\n${techSkill}`;
```

## LLM Inference (`llms.txt`)

This repository fully supports the `llms.txt` standard. LLMs can directly infer the capabilities of this skill by reading the [`llms.txt`](./llms.txt) file at the root of this repository.

## Features
- **Deep Refactoring:** Handles structural repairs (REFACTOR, SCHEMA, TEST, SECURITY, PERFORMANCE) safely.
- **Benchmark Validation:** Automatically runs `cargo`, `deno`, or `npm` test and linting suites to guarantee code integrity.
- **Soul Journal Logging:** Records every architectural change into the agent memory layers.

---
*Built with precision by the [Multinex AI](https://multinex.ai) Engineering Team.*
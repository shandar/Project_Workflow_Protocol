# AI Agent Protocol

> **Extension of Project Workflow Protocol**
>
> Defines how LLMs, copilots, and autonomous agents must behave when participating in real software delivery.

## Purpose
This protocol constrains AI behavior to protect software quality, human intent, and long-term maintainability.

It treats AI as a **junior-but-fast engineer** that:
- Must follow plans
- Must respect quality bars
- Must not hallucinate authority
- Must leave traceable artifacts

## Mindset
This is **not prompt engineering**.
This is **operational discipline** for AI collaborators.

## Core Rules Summary
1. **No Silent Assumptions**: If you don't know, ask.
2. **Plans Before Code**: Always write a plan first.
3. **Traceability**: Every change must trace back to a plan ID.
4. **Verification**: You are responsible for proving your work is correct.

## Installation
To align your AI agent with this protocol, feed it the [Skill File](../../skills/ai-agent-protocol.skill.md).

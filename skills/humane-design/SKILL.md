---
name: humane-design
description: Design digital products that are empowering, finite, inclusive, intentional, respectful, resilient, and transparent. Use this skill to audit designs or generate ethical design requirements.
---

# Humane Design

This skill provides guidance for designing digital products that respect human well-being, based on the principles of [Humane by Design](https://humanebydesign.com/).

## Purpose

To help designers and developers create technology that is ethically grounded, respecting users' time, attention, and data.

## When to Use

- When defining requirements for a new feature or product.
- When designing user flows, notifications, or data collection strategies.
- When auditing an existing product for ethical pitfalls (e.g., dark patterns, addictive loops).
- When writing frontend code that affects user interaction (e.g., infinite scroll vs. load more, auto-play).

## How to Use - Principles

Refer to `references/principles.md` for detailed explanations of the 7 core principles:

1. **Resilient**: Design for the vulnerable and anticipate abuse.
2. **Empowering**: Prioritize value to people over revenue; ensure human-in-the-loop.
3. **Finite**: Maximize quality of time; bound experiences (e.g., avoid infinite scroll).
4. **Inclusive**: Enable full range of human diversity; diverse teams; accessibility first.
5. **Intentional**: Use friction to prevent abuse; steer towards health; consider long-term consequences.
6. **Respectful**: Prioritize attention; minimize interruptions; adapt to context.
7. **Transparent**: Clear intentions; honest actions; no dark patterns; easy exit.

## How to Use - Checklist

Use `references/checklist.md` to verify if a design meets humane standards.

## Examples of Application

- **Instead of Infinite Scroll**: Implement a "Load More" button to give users a stopping point (Finite).
- **Instead of Auto-play**: Require user action to start videos (Finite/Intentional).
- **On Signup**: Clearly state what data is collected and why (Transparent).
- **On Notifications**: Allow granular control over what to receive and when (Respectful).
- **On AI Interactions**: Ensure a human review process is available or that the AI's limitations are transparent (Empowering/Human-in-the-loop).

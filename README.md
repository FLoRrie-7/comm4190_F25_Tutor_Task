# How to Tutor a Tutor -- Iterating an LLM Tutor

This repo documents a small, hands-on study of how different prompting styles change an LLM’s tutoring behavior. It includes **two baseline tutoring sessions** (normal prompt vs. system tutoring prompt), **a reflective analysis of wording/communication moves**, a lightweight **fine-tuning plan for the tutor system prompt**, and a **follow-up session using the revised prompt**.

## What’s inside

***Normal_prompting.ipynb***
A tutoring interaction using a “normal” ad-hoc prompt. Use this as the control condition to compare pacing, tone, and cognitive load.

***System_prompting.ipynb***
A tutoring interaction using a structured system tutoring prompt (diagnose → scaffold → elicit → apply → wrap). Highlights strengths and pain points vs. the normal prompt.

***Observation&Reflection.ipynb***
Your reflection notebook, with three parts:

1. Subjective Experience (where the flow helped/hurt; moments of overload, motivation dips)

2. Specific Wording as Communicative Strategies (quote-level observations from both sessions)

3. Fine-tuning Strategy & Goals (the “wandering-learner resilient” tweaks: energy check, small wins, micro-tasks, two-choice menus)

***FineTuned_prompting.ipynb***
A tutoring interaction using the revised, resilience-focused system prompt. Shows how the small edits affect pacing, agency, and checks for understanding.

## Suggested reading path

Normal_prompting.ipynb → 2) System_prompting.ipynb →

Observation&Reflection.ipynb → 4) FineTuned_Tutor_Session.ipynb

This mirrors the project’s logic: baseline → structured → analyze → iterate.

## Why this repo might help you

1. Compare communication approaches (menus vs. micro-turns, exposition vs. elicitation).
2. See minimal system-prompt edits that improve learning flow when a learner is tired or pushes back.
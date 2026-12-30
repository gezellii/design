+++
title = "Certainty as a Feature"
date = "2024-03-01"
[extra]
labels = ["Web", "AI for Productivity"]
image = "workflow_cover.png"
summary = """Workflow users don't want magic — they want a machine that executes exactly what they configured, every time. This is the design story of building an agentic workflow tool at Zoom: making AI invisible enough to feel deterministic.
"""
+++

# Certainty as a Feature

<p class="time">@Zoom, 2025–Present</p>

<span class="intro">
<span class="bg" style="width: 50%;">

## Background

Agentic AI is often associated with autonomy and surprise — systems that take initiative, infer intent, and do more than you asked. But workflow users come with a fundamentally different contract in mind. A workflow is a **promise**: configure it once, and it runs exactly that way, every time.

This project is about what it means to design an agentic tool that keeps that promise.

</span>
<span class="role" style="width: 50%;">

## My Role

This was a 0-to-1 project. I was responsible for end-to-end design across the traditional workflow builder and the AI-integrated layer.

Research: User interviews, Competitive analysis, Mental model mapping

Design: CUI, Interaction design, Prototyping, Motion design

</span>
</span>

---

## The Core Tension

Workflow automation flips the typical AI trust problem. Users here aren't looking for a smart assistant. They're looking for a reliable machine. This means the agentic capability has a specific job: reduce the friction of setup, not expand the scope of execution.

---

## Three Design Principles

### 1. What You See Is What Runs

<div style="display: flex; gap: 32px; align-items: flex-start;">
<div style="width: 50%;">

The workflow's behaviour at runtime must be **100% predictable** from the setup screen.

If a run quietly differs from the setup, the user can no longer reason about what happened. Though this is common with agents, we rejected bringing that black box into workflows.

So we keep the canvas with each step visible instead of an all-in conversation. The setup screen works as the contract: every step shown there is the step that runs, and nothing is added, reordered, or inferred at runtime.

</div>
<div style="width: 50%;">

<img src="/zoom_workflow_setup_vs_run.png" width="100%" alt="Setup screen and run log side by side">

</div>
</div>

### 2. Human Confirmation Before Execution

<div style="display: flex; gap: 32px; align-items: flex-start;">
<div style="width: 50%;">

AI can infer, suggest, and pre-fill, but nothing runs without the user explicitly signing off.

Workflows often act on other people's data or send messages on the user's behalf, so an action taken on a guess is hard to undo. Suggestions help people set up faster, but they should never decide for the user. The moment of confirmation is where users shift from "I think this is right" to "I know this will run."

</div>
<div style="width: 50%;">

<img src="/zoom_workflow_confirm.png" width="100%" alt="Confirmation step">

</div>
</div>

### 3. Errors Read Like Machine Failures, Not AI Mistakes

<div style="display: flex; gap: 32px; align-items: flex-start;">
<div style="width: 50%;">

When something goes wrong, the wording matters. "Step 3 failed: missing permission" tells the user what broke and where, so they can fix it. "The AI misunderstood your intent" makes the tool sound unpredictable and leaves the user with nothing to act on.

So we wrote every error state in mechanical failure language: specific, located, and actionable. The goal is to keep the user in control when failures are understandable and fixable, not blamed on AI opacity.

</div>
<div style="width: 50%;">

<img src="/zoom_workflow_error.png" width="100%" alt="Error state example">

</div>
</div>

---

## The Agentic Feel: Keeping the Magic Alive

<div style="display: flex; gap: 32px; align-items: flex-start;">
<div style="width: 50%;">

Stripping back AI's visible footprint creates a risk: the product starts to feel like a dumb form. The answer was to invest in **motion and micro-interactions** that communicate intelligence without claiming it.

</div>
<div style="width: 50%;">

<img src="/workflow_running.gif" width="100%" alt="Animated workflow run: steps complete in sequence with micro animations">

</div>
</div>

---

## What I Learned

**Certainty is a design material.** In agentic tools, you have to design certainty: make it tangible, legible, and trustworthy at the UI level.

Working without a dedicated PM meant I had to define the boundaries myself: what the AI may suggest, what the user must confirm, and what the workflow does at runtime.

---

*This project is ongoing. Case study last updated 2026.*

# Accessibility Commitment & Standards

Accessibility is a core engineering requirement across my projects—not an afterthought. As interfaces evolve toward autonomous agents, voice, and multimodal experiences, inclusive design and disciplined conventions ensure that everyone gets brought along rather than left behind.

## Target Standards
* **Web & UI Blueprints:** Engineered to meet **WCAG 2.2 Level AA** conformance across desktop and mobile viewports.
* **Agentic & Multimodal Workflows:** Structured outputs, tool schemas (`MCP` / `A2A`), and human-in-the-loop checkpoints are designed to remain transparent, predictable, and compatible with assistive technologies.

## Baseline Engineering Practices
Every UI component, template, or interactive demo in this repository follows these baseline rules:

1. **Semantic Structure & Landmarks:** Use native HTML5 elements (`<header>`, `<nav>`, `<main>`, `<section>`, `<button>`) and logical heading hierarchy (`<h1>` → `<h3>`) before reaching for custom ARIA roles.
2. **Full Keyboard Navigation:** Every interactive control must be reachable and operable via keyboard alone (`Tab`, `Enter`, `Space`, `Escape`), with visible focus indicators and zero keyboard traps.
3. **Screen Reader Clarity:**
   * Meaningful `alt` text on informative visuals; `alt=""` or `aria-hidden="true"` on decorative icons and emojis.
   * Explicit `<label>` associations and `aria-describedby` hints on all form inputs and status messages.
4. **Color, Contrast & Motion:**
   * Minimum **4.5:1** contrast ratio for normal text and **3:1** for large text and UI boundaries.
   * Never rely on color alone to convey state (pair colors with text labels or icons).
   * Respect `prefers-reduced-motion` for animations and transitions.
5. **Agentic & Conversational UX:**
   * Provide clear, plain-language status updates for asynchronous agent tasks and tool calls (`aria-live="polite"` where applicable).
   * Ensure human-approval gates and payment/action mandates can be reviewed and confirmed easily using keyboard or screen reader navigation.

## Reporting an Accessibility Issue
If you encounter any barrier using a blueprint, demo, or documentation in this repository, please open an issue or reach out via [LinkedIn](https://www.linkedin.com/in/lindsayroseryan) with:
* The page, component, or workflow affected
* The assistive technology or browser/OS combination used
* A brief description of the barrier encountered

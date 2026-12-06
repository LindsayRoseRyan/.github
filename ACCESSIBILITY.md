# Accessibility Standards

Accessibility is a core engineering requirement across my projects. As software shifts toward agents, voice, and multimodal interfaces, clean structure and consistent engineering practices make sure everyone can use what we build.

## Target Standards
* **Web & UI Projects:** Built to meet **WCAG 2.2 Level AA** across desktop and mobile screens.
* **Agentic & Multimodal Workflows:** Structured outputs, tool schemas (`MCP` / `A2A`), and human approval steps are kept clear, predictable, and compatible with assistive tech.

## Baseline Practices
Every UI component, template, or interactive demo in this repository follows these baseline rules:

1. **Semantic HTML:** Use native landmarks (`<header>`, `<nav>`, `<main>`, `<section>`, `<button>`) and clean heading order (`<h1>` to `<h3>`) before reaching for custom ARIA.
2. **Full Keyboard Support:** Every interactive control works by keyboard alone (`Tab`, `Enter`, `Space`, `Escape`), with clear focus outlines and no keyboard traps.
3. **Screen Reader Clarity:**
   * Descriptive `alt` text on meaningful images; `alt=""` or `aria-hidden="true"` on decorative icons and emojis.
   * Explicit `<label>` associations and `aria-describedby` hints on form inputs and status messages.
4. **Color, Contrast & Motion:**
   * At least **4.5:1** contrast for normal text and **3:1** for large text and UI borders.
   * Never rely on color alone to convey state (pair colors with text labels or icons).
   * Honor `prefers-reduced-motion` for animations and transitions.
5. **Agentic UX:**
   * Plain-language status updates for background agent tasks (`aria-live="polite"` where applicable).
   * Keyboard-friendly approval controls for human confirmation steps and payment/action mandates.

## Reporting an Issue
If you run into an accessibility barrier using a blueprint, demo, or doc in this repository, please open an issue or reach out on [LinkedIn](https://www.linkedin.com/in/lindsayroseryan) with:
* The page, component, or workflow affected
* The assistive technology or browser/OS used
* A quick note on what got in the way

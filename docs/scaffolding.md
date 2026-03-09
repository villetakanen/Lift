# Scaffolding: Lift (Antigravity Edition)

**Status:** Proposed

**Date:** 2026-03-08

## Vision

### The Problem

UI/UX design research is manual and lossy. When you need to understand how real products solve a design problem (e.g., "multi-step onboarding" or "complex data tables"), you search, open tabs, squint, and eventually close them. Nothing is captured.

Previous attempts to automate this using headless browsers (Playwright) and basic LLMs failed. They resulted in shallow, technical-only analysis ("this site uses React") rather than genuine UX insight, and the resulting UI was overly stylized with "AI" aesthetics that distracted from the core purpose. The knowledge base grew in file count, but failed to actually _compound_ into meaningful design intelligence.

### The Solution

Lift is a local, self-contained knowledge base of real-world UI/UX design examples, powered by **Antigravity** and **Gemini 3.1 High**, and paired with a brutally minimalist Astro viewer.

**Part 1: The Engine (Antigravity + Gemini 3.1 High).** Instead of a brittle Playwright script, Antigravity uses its true browser control to navigate, interact with, and visually capture real user flows. It passes these visual captures to Gemini 3.1 High, which is explicitly prompted to analyze deep UX principles: visual hierarchy, interaction cost, typography scaling, and cognitive load.

**Part 2: The Knowledge Base.** A plain `./lifts` directory at the project root. It is entirely git-ignored. No monorepo, no complex packaging. It contains markdown files, screenshots, and—crucially—a `synthesis.md` file for each category where Gemini is forced to compare new findings against existing ones to generate true, compounding pattern recognition.

**Part 3: The Viewer.** An Astro app that reads directly from the `./lifts` folder. It has zero "AI sparkles," zero gradients, and zero fluff. It uses a strict, utilitarian, museum-gallery design language (black, white, gray, functional typography) designed solely to get out of the way and let the design captures shine.

## Output Files

This scaffolding doc defines the architecture and the instructions for the Antigravity workflow.

|   |   |
|---|---|
|**File**|**Purpose**|
|`docs/vision.md`|Full project vision and rationale|
|`.antigravity/workflows/lift.yaml`|The Antigravity automation harness|
|`docs/PROMPT_GUIDELINES.md`|Strict instructions for Gemini 3.1 High's UX analysis|

## Architectural Decisions

### 1. Drop the Monorepo

The previous monorepo was overkill for personal, non-versioned data.

- **New approach:** A standard Astro project. The content lives in `./lifts` at the project root.
    
- **Vite Magic:** Astro's `src/content/config.ts` uses `loader: glob({ pattern: "**/*.md", base: "../lifts" })` (or similar file-system linking) to pull data directly from the local folder. The `./lifts` directory is added to `.gitignore`.
    

### 2. Antigravity as the Harness

We ditch the custom CLI and Claude/Playwright setup.

- **New approach:** Antigravity provides native browser driving. It can actually click through a multi-step onboarding flow or trigger a hover state before taking a screenshot.
    

### 3. Deep UX Analysis (Gemini 3.1 High)

The analysis must go beyond surface-level tech stacks.

- **New approach:** Gemini 3.1 High is instructed to ignore whether a site uses WordPress or React. It must analyze:
    
    - **Cognitive Load:** How much information is presented at once?
        
    - **Interaction Cost:** How many clicks/scrolls to achieve the primary goal?
        
    - **Visual Hierarchy:** Where does the eye go first, second, third?
        
    - **Friction:** What are the dark patterns or points of confusion?
        

### 4. True Compounding Knowledge

A folder of 50 markdown files is not compounding knowledge; it's just a pile.

- **New approach:** For every category (e.g., `lifts/mobile-nav/`), there must be a `synthesis.md` file. When Antigravity runs a new lift, it passes the _existing_ `synthesis.md` to Gemini 3.1 High and asks it to update the global synthesis with the new findings, forcing comparison and pattern extraction.
    

### 5. Utilitarian UI Design

The previous UI felt "atrocious and AI-themed".

- **New approach:** The Astro viewer must be strictly functional. Swiss minimalist typography (e.g., Inter or Helvetica). Monospaced fonts for metadata. 1px solid gray borders. High-contrast monochrome palette. The UI must feel like a lightweight native macOS finder window or a professional photography light table.
    

## Content Model

The data lives in `lifts/`.

```
lifts/
  mobile-navigation/
    _synthesis.md         <-- The compounding knowledge file
    stripe.md
    stripe.png
    airbnb.md
    airbnb.png
```

**Example Frontmatter for `stripe.md`:**

```
problem: "mobile-navigation"
title: "Stripe"
url: "[https://stripe.com](https://stripe.com)"
screenshot: "./stripe.png"
dateCrawled: 2026-03-08

ux:
  hierarchy: "..."
  interaction_cost: "..."
  cognitive_load: "..."
  typography: "..."
  notable_patterns: ["bottom-sheet", "haptic-feedback-implied"]
```

## The Antigravity Workflow (`.antigravity/workflows/lift.yaml`)

This workflow defines the orchestration.

```
name: Lift Design Pattern
description: Navigate to a URL, capture the UX, and analyze it using Gemini 3.1 High.

inputs:
  - name: topic
    description: "The design problem category (e.g., 'pricing-tables')"
  - name: url
    description: "The URL to lift"
  - name: instructions
    description: "Specific things to look for or interact with before capture"
    default: "Wait for full load and capture the main viewport"

steps:
  - name: Setup Directory
    action: local.run_bash
    command: "mkdir -p lifts/${{ inputs.topic }}"

  - name: Browser Capture
    action: browser.navigate_and_capture
    url: "${{ inputs.url }}"
    instructions: "${{ inputs.instructions }}"
    output_image: "lifts/${{ inputs.topic }}/${{ timestamp }}.png"

  - name: Read Existing Synthesis
    action: local.read_file
    path: "lifts/${{ inputs.topic }}/_synthesis.md"
    ignore_missing: true
    register: existing_synthesis

  - name: Deep UX Analysis (Gemini 3.1 High)
    action: llm.generate
    model: gemini-3.1-high
    prompt: |
      You are an elite UX/UI Researcher. Analyze the provided screenshot of ${{ inputs.url }}.
      DO NOT discuss the underlying tech stack (e.g., React, WordPress).
      
      Focus strictly on:
      1. Visual Hierarchy (Where does the eye go?)
      2. Cognitive Load (Is it overwhelming or focused?)
      3. Interaction Cost (Effort to parse or use)
      
      Return a raw JSON object matching the required frontmatter schema.
    images:
      - "lifts/${{ inputs.topic }}/${{ timestamp }}.png"
    register: analysis_json

  - name: Update Category Synthesis
    action: llm.generate
    model: gemini-3.1-high
    prompt: |
      You are maintaining a compounding UX research database for the topic: ${{ inputs.topic }}.
      Here is the current synthesis of all patterns we've seen:
      ${{ existing_synthesis.content }}
      
      Here is a new example we just analyzed:
      ${{ analysis_json.content }}
      
      Rewrite the synthesis document to incorporate how this new example confirms, subverts, or introduces new design patterns to our overall understanding of this topic.
    register: new_synthesis

  - name: Write Files
    action: local.run_bash
    command: |
      # Write the individual markdown file
      # Write the new synthesis file back to disk
```

_(Note: Pseudo-yaml tailored to typical Antigravity workflow syntax)._

## File Structure

```
lift/
├── .antigravity/
│   └── workflows/
│       └── lift.yaml              # The Antigravity harness
├── docs/
│   ├── vision.md
│   └── PROMPT_GUIDELINES.md       # Rules for Gemini 3.1 High
├── src/                           # Astro App
│   ├── content/
│   │   └── config.ts              # Zod schemas, points to ../lifts
│   ├── pages/
│   │   ├── index.astro            # Topic list
│   │   └── [topic]/
│   │       ├── index.astro        # Topic synthesis + grid of examples
│   │       └── [example].astro    # Individual deep dive
│   └── styles/
│       └── global.css             # Brutalist, minimal CSS
├── lifts/                         # git-ignored local KB
│   └── .gitkeep
├── astro.config.mjs
├── biome.json
├── package.json
└── tsconfig.json
```

## Implementation Sequence

1. **Base Setup:** Initialize Astro empty project. Add Biome for linting.
    
2. **Local Data Wiring:** Create `./lifts` and add it to `.gitignore`. Configure Astro's `content/config.ts` to map a collection to this folder using local globbing.
    
3. **The Viewer UI:** Build the Astro pages (`/`, `/[topic]`, `/[topic]/[example]`). Apply strict CSS. No Tailwind, just standard CSS variables for a high-contrast, black-and-white brutalist aesthetic.
    
4. **Antigravity Harness:** Write the `.antigravity/workflows/lift.yaml` file. Test it locally to ensure it can open a native browser, capture the viewport, and write the image to `./lifts`.
    
5. **Gemini 3.1 High Integration:** Refine the system prompts in the workflow to guarantee the LLM outputs strict UX critique (ignoring tech stacks) and successfully updates the `_synthesis.md` file for true compounding knowledge.
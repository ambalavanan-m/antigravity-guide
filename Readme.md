# Antigravity Daily Guide

A lightweight, single-file web guide designed to help developers conserve their weekly quota on the **Google AI Pro Trial** (`Gemini 4 Helium` & `Hydrogen`).

## Overview

By default, `Gemini 4 Helium` uses **High** thinking mode, and every message re-sends the full conversation history. This guide provides practical daily habits, interactive tools, and copy-paste prompt templates to reduce token burn and extend your weekly usage limit.

## Features

- **The 3 Golden Rules (+ Batching):** Core habits for choosing the right model settings, managing chat length, targeting exact files with `@`, and batching requests.
- **Interactive Daily Checklist:** A morning routine checklist saved automatically to your browser via `localStorage` with a one-click reset.
- **Model & Thinking Level Reference:** A clear breakdown of when to use `Minimal`, `Low`, `Medium`, and `High` thinking levels across `Helium` and `Hydrogen`.
- **Real-World Comparisons:** Side-by-side examples of prompts that burn quota vs. prompts that save quota (for bug fixes and new features).
- **Copy-Paste Prompt Templates:** Ready-to-use templates for bug fixes and feature planning with built-in copy buttons.
- **Weekly Quota Pacing Calculator:** An interactive tool to calculate your remaining daily quota percentage based on workdays left.
- **Essential Slash Commands:** A quick-reference table for `/compact`, `/plan`, `/btw`, `/learn`, `/boost`, and `/swarm`.

## Tech Stack

- **HTML5** — Semantic single-file structure
- **CSS3** — Responsive layout with CSS custom properties, Flexbox, and Grid (zero external frameworks)
- **Vanilla JavaScript** — Handles `localStorage` checklist persistence, pacing calculations, and clipboard copying

## Getting Started

Because the entire guide is self-contained in a single HTML file, there is no build step or installation required.

1. Download or clone the repository.
2. Open `index.html` (or your saved `.html` file) directly in any modern web browser.
3. Bookmark the page for quick daily reference.

## Usage Notes

- Checklist progress is stored locally in your browser under the `localStorage` key `agy_simple_checks`.
- No data is sent to any external server; everything runs offline in the browser.

## License

This project is open source and free to customize for your personal or team workflow.
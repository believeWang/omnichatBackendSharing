# CLAUDE.md

This file provides guidance to Claude Code (claude.ai/code) when working with code in this repository.

## Project Overview

This is a Slidev presentation project - a slides maker and presenter designed for developers. Slidev allows creating presentations using Markdown with Vue.js components and advanced features.

## Development Commands

- `pnpm install` - Install dependencies
- `pnpm dev` or `slidev --open` - Start development server at http://localhost:3030
- `pnpm build` or `slidev build` - Build presentation for production
- `pnpm export` or `slidev export` - Export presentation to PDF/images

Note: This project uses pnpm as the package manager (configured in .npmrc with shamefully-hoist=true).

## Architecture

- **slides.md** - Main presentation content in Markdown format with frontmatter configuration
- **components/** - Custom Vue components (e.g., Counter.vue) that can be used in slides
- **pages/** - Additional slide pages that can be imported (e.g., imported-slides.md)
- **snippets/** - External code snippets (e.g., external.ts) that can be referenced in slides

## Slide Structure

Slides are written in Markdown with special frontmatter and Vue component support:
- Frontmatter at the top defines theme, title, transitions, and other configuration
- Slides are separated by `---`
- Supports Vue components, animations, LaTeX, diagrams (Mermaid, PlantUML)
- Can embed interactive code editors with `{monaco}` and `{monaco-run}`

## Key Features Used

- Theme: seriph (can be switched to 'default' or other themes)
- Transitions: slide-left, fade-out, slide-up
- Interactive elements: v-click animations, v-motion, v-drag
- Code highlighting with TypeScript support and TwoSlash
- External component integration and custom layouts
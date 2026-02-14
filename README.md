# ecosystem-integration-compatibility

A scalar ObjectiveAI function that evaluates whether a software library will integrate smoothly into a project's existing technical ecosystem.

## Overview

This function assesses ecosystem integration compatibility by evaluating how well a library will work with a project's:

1. **Technical Stack** - Framework (React, Vue, Angular, etc.), rendering model (CSR, SSR, SSG), build system (Vite, Webpack, esbuild), module format, and tooling support
2. **Platform & Runtime Compatibility** - Support across browsers, Node.js, edge runtimes (Cloudflare Workers, Vercel Edge), mobile (React Native), Electron, and OS-specific requirements
3. **Dependency Health & Ecosystem Fit** - Dependency conflicts, bloat, alignment with project philosophy, TypeScript support, testing framework compatibility, and package manager alignment

## Input

The function accepts two required inputs:

- **context** (string): Project context describing technology stack, target platforms, build tools, constraints, and any specific requirements. Example: "React 18 with Next.js 14 (App Router). Target platforms: modern browsers, Node.js 20. Build: Vite 5 with SWC. TypeScript 5.3 strict mode. Package manager: pnpm. Testing: Vitest. No edge runtime deployment."

- **library** (string): Name or description of the library being evaluated. Example: "TanStack Query v5" or "three.js"

## Output

Returns a numeric score from **0.0 to 1.0** representing ecosystem integration compatibility:

- **0.0** - Serious conflicts or platform incompatibility. The library fundamentally cannot work in this ecosystem.
- **0.5** - Partial integration with workarounds needed. The library can be used but requires significant modifications, configuration, or workarounds.
- **1.0** - Seamless integration. The library works perfectly with the project's ecosystem as if designed for it.

## Use Cases

- **Library Selection** - Choose between competing libraries based on actual ecosystem fit, not just features
- **Migration Planning** - Evaluate whether existing dependencies will survive a framework or build tool migration
- **Architecture Review** - Assess candidate libraries against planned technical stacks before committing
- **Technical Debt** - Identify libraries that have become incompatible as projects evolve (new platforms, tools, frameworks)
- **Dependency Auditing** - Systematically evaluate all dependencies for ecosystem compatibility

## Implementation

The function uses three vector completion tasks to independently evaluate each dimension:

1. **Technical Stack Compatibility** - 4-response task covering framework alignment, rendering models, build systems, module formats, and TypeScript support
2. **Platform & Runtime Compatibility** - 3-response task assessing multi-platform support and runtime constraints
3. **Dependency Health & Ecosystem Fit** - 5-response task evaluating dependency conflicts, bloat, and tooling integration

Each task independently scores the library-context pair from 0.0 to 1.0. The final score aggregates these three scores, with emphasis on the principle that a catastrophic failure in any single dimension significantly impacts the overall score.

## Examples

### Example 1: Perfect Match
```
Context: React 18 with Next.js 14, Vite, TypeScript strict, pnpm, Vitest
Library: TanStack Query v5
→ Output: ~0.95 (seamless technical stack fit, universal platform support, excellent ecosystem integration)
```

### Example 2: Framework Mismatch
```
Context: Vue 3 with Nuxt 3, Vite, TypeScript, pnpm
Library: React Router v6
→ Output: ~0.05 (incompatible framework, cannot be used)
```

### Example 3: Platform Mismatch
```
Context: Cloudflare Workers edge runtime, no filesystem, no native addons
Library: node-fetch v2 with native bindings
→ Output: ~0.15 (incompatible platform, forbidden APIs)
```

### Example 4: Workarounds Required
```
Context: Create React App (CRA), no custom webpack config
Library: Custom webpack loader
→ Output: ~0.45 (would require ejecting CRA or bundler workarounds)
```

## Specification

See SPEC.md for full specification details.

## Essay

See ESSAY.md for philosophical grounding on ecosystem integration compatibility, including detailed exploration of why context-dependent compatibility matters more than abstract library quality.

## Tasks

See ESSAY_TASKS.md for detailed descriptions of each evaluation task.
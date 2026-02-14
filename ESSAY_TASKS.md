# ESSAY_TASKS.md

## Task Descriptions for ecosystem-integration-compatibility Function

The following three tasks decompose the holistic ecosystem integration compatibility evaluation into distinct, critical dimensions. Each task evaluates a fundamental aspect of how well a library will integrate into the specified project context.

---

### Task 1: Technical Stack Compatibility

**Description:**

Evaluate the library's compatibility with the project's core technical infrastructure: framework, rendering model, build system, and module format.

This task assesses:
- **Framework Alignment**: Does the library work with the project's framework (React, Vue, Angular, Svelte, Next.js, etc.)? Is it framework-agnostic, framework-specific (for the right framework), or framework-hostile? Does it provide appropriate lifecycle integration (hooks, composables, services)? Does it respect the framework's paradigms?
- **Rendering Model Compatibility**: Does the library work with the project's rendering strategy (client-side only, SSR, SSG, hybrid)? Does it avoid browser-only APIs in SSR contexts, or provide appropriate conditional loading? Does it handle React concurrent rendering, Strict Mode, or other modern rendering constraints?
- **Build System Integration**: Does the library work with the project's build tools (Webpack, Vite, esbuild, Rollup, Turbopack)? Is it available in the correct module format (ESM, CommonJS, dual)? Does it support tree-shaking? Are there any bundler-specific issues or required plugins?
- **State Management & Component Model**: Does the library integrate cleanly with the project's state management approach and component patterns, or does it create impedance mismatches?

The evaluation should produce a score where:
- **LOW/0.0**: The library fundamentally cannot work with the technical stack (wrong framework, incompatible rendering model, unbuildable)
- **HIGH/1.0**: The library is designed specifically for this stack and integrates seamlessly

---

### Task 2: Platform & Runtime Compatibility

**Description:**

Evaluate whether the library works across all of the project's target platforms and runtime environments without introducing compatibility issues or platform-specific failures.

This task assesses:
- **Multi-Platform Support**: Does the library work on all target platforms specified in the project context (browsers, Node.js, edge runtimes, mobile/React Native, Electron, etc.)? Are there platform-specific features that break on certain targets?
- **Browser Compatibility**: If targeting browsers, does it work in all required browser versions? Does it require modern APIs that need polyfills? Is it mobile-browser compatible?
- **Runtime Environment Constraints**: For edge runtimes (Cloudflare Workers, Vercel Edge, Deno Deploy), does it avoid forbidden APIs (filesystem, native addons, long-running processes)? For Node.js, does it work with the specified versions? Does it respect environment-specific limitations?
- **Native Dependencies & OS Compatibility**: Does the library avoid problematic native addons unless the platform supports them? Does it work cross-platform (Windows, macOS, Linux) where needed?
- **Runtime Assumptions**: Does the library make assumptions about global objects, APIs, or execution models that may not hold across all target environments?

The evaluation should produce a score where:
- **LOW/0.0**: The library cannot run on one or more critical target platforms
- **HIGH/1.0**: The library works flawlessly across all specified platforms and runtimes

---

### Task 3: Dependency Health & Ecosystem Fit

**Description:**

Evaluate the library's dependency footprint, potential for conflicts, and overall fit within the project's existing dependency ecosystem and development tooling.

This task assesses:
- **Dependency Conflicts**: Does the library create version conflicts with existing dependencies? Are there transitive dependency incompatibilities that would require resolution strategies, patches, or forks? Does it pin dependencies in ways that conflict with the project's package manager strategy?
- **Dependency Bloat**: What is the library's dependency footprint? How many packages does it transitively pull in? Is this proportionate to its functionality? In bundle-size-sensitive contexts (frontend, edge, serverless), does this create unacceptable overhead?
- **Dependency Philosophy Alignment**: Does the library's approach to dependencies (minimalist vs. maximalist) align with the project's philosophy? Is there significant overlap with dependencies already in use, minimizing incremental cost?
- **Tooling Compatibility**: Does the library work with the project's TypeScript version and provide quality type definitions? Does it integrate with testing frameworks (Jest, Vitest, Mocha)? Is it compatible with linting, formatting, and static analysis tools? Are there testing or mocking challenges?
- **Package Manager Compatibility**: Does the library work with the project's package manager (npm, yarn, pnpm, bun) and its resolution strategy? Are there peer dependency issues or hoisting problems?

The evaluation should produce a score where:
- **LOW/0.0**: Severe dependency conflicts, unacceptable bloat, or fundamental tooling incompatibility
- **HIGH/1.0**: Clean dependency tree with no conflicts, minimal bloat, and excellent tooling support

---

## Task Scoring Integration

These three tasks collectively evaluate the four pillars identified in the essay:
- **Task 1** covers Framework Integration and Build System & Tooling Compatibility (technical stack)
- **Task 2** covers Platform Support (runtime environments)
- **Task 3** covers Dependency Conflicts & Bloat and remaining Build System & Tooling aspects (ecosystem fit)

Each task produces a score from 0.0 to 1.0. The final ecosystem integration compatibility score should be derived from these three task scores in a way that reflects their collective importance, with particular attention to the principle that a catastrophic failure in any dimension should heavily weight the overall score downward.
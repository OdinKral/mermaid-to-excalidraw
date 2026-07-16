# AGENTS.md — mermaid-to-excalidraw

**What it is**: TypeScript library that converts Mermaid diagram definitions to Excalidraw format (elements + files). Published as `@excalidraw/mermaid-to-excalidraw` on npm. Supports flowcharts, ERDs, state diagrams, class diagrams, and sequence diagrams.

## How to run

**Install**: `yarn` (or `npm install`)

**Build**: `yarn build` — compiles TypeScript to `dist/` directory

**Playground (dev server)**: `yarn start` — local Vite dev server for testing diagrams interactively

**Run tests**: `yarn test` (unit tests via vitest) or `yarn test:visual` (visual regression tests via Playwright)

## Agent surfaces

This is a **library**, not a service. Agents interact with it through:

1. **Main API**: `parseMermaidToExcalidraw(definition: string, config?: MermaidConfig): Promise<{elements, files}>`
   - Async function exported from `dist/index.js`
   - Takes Mermaid diagram source + optional config
   - Returns Excalidraw elements and embedded files

2. **Config interface**: `MermaidConfig` (see README.md for full spec)
   - `startOnLoad`, `flowchart.curve`, `themeVariables.fontSize`
   - `maxEdges` (default 500), `maxTextSize` (default 50000)

3. **No server API** — this is not a web service; it's a library imported into other projects

4. **No CLI** — use via JavaScript/TypeScript import only

5. **No MCP** — library usage is through direct imports, not remote calls

## Read state: test validation

Since this is a library with no server state, validation happens through:

- **Unit tests**: `npm test` — 47 tests covering API, config parsing, diagram type handling
- **Visual tests**: `npm run test:visual` — Playwright-based regression testing (snapshots in `visual-tests/`)
- **Linting**: `npm run test:code` — ESLint with zero warnings

## Test command

```bash
npm test                    # Run all unit tests
npm run test:visual         # Visual regression tests
npm run test:code           # Linting
npm run build               # Verify build succeeds
```

## Accuracy + safety notes

- **Diagram types**: Currently handles Flowchart, ERD, State, Class, and Sequence diagrams. Unsupported types will throw an error.
- **Size limits**: Respects `maxEdges` and `maxTextSize` config to prevent resource exhaustion.
- **Async**: Always async; use await or .then().
- **Error handling**: Throws on invalid Mermaid syntax or unsupported diagram types — wrap in try/catch.
- **Browser-only**: Uses DOM APIs (Mermaid rendering). Works in Node with jsdom; does not work in isolated runtimes.
- **Font handling**: Requires Excalidraw fonts to be loaded separately (see playground for example).

## Export surface for agents

From `src/index.ts`:
- `parseMermaidToExcalidraw(definition, config?)` — main entry point
- `MermaidConfig` interface — configuration options
- `ExcalidrawConfig` interface — internal Excalidraw config

Diagram type parsers live in `src/parser/` (flowchart, erd, state, class, sequence). Agents needing to extend diagram support should add a new parser module.

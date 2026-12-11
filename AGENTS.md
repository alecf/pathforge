## Coding patterns

- Treat most data like it is readonly: do not modify objects or arrays in place, instead make a copy of the data and modify the copy using patterns like object spread or array spread.
- If you need to modify data, make a copy of the data and modify the copy.
- If you need to modify data in a way that is not supported by the data structure, use patterns like object spread or array spread to modify the data.
- Try to use functional patterns like map, filter, etc (but not reduce, it is too complicated).
- Avoid using `let` or `var` to declare variables, instead use `const`.
- Avoid using `forEach` to iterate over or create arrays, instead use `map` or `filter`.
- Avoid complex ternary operators, instead use `if` statements.
- For more complex logic, use functions to encapsulate the logic, rather than using `let`.
- Avoid explicitly casting types with `as`, instead use type inference, and/or use `satisfies` to assert the type of the data.

## Checks

```bash
bun install           # dependencies, from bun.lock
bun run lint          # biome lint
bun run typecheck     # tsc --noEmit
bun run test          # vitest run
bun run build         # next build
```

CI installs with `bun install --frozen-lockfile` and runs the four checks on
every pull request. `next.config.js` imports `src/env.js`, so the build loads
the env schema — set `SKIP_ENV_VALIDATION=true` when running it without Strava
credentials or a database.

Bun is the package manager: add and remove packages with `bun add` /
`bun remove` and commit `bun.lock`. Run the tests with `bun run test`, not
`bun test` — that is Bun's own test runner, not Vitest.

Linting is Biome (`biome.json`), not ESLint. Lint fails on warnings too, so a
rule is either fixed or turned off — suppress a single case with
`// biome-ignore lint/<group>/<rule>: <reason>`.

## Tests

Vitest, config in `vitest.config.ts`, tests live next to the code as
`*.test.ts`. `src/test/setup.ts` fills in throwaway env vars, so no real
credentials are needed and nothing in the suite reaches the network.

Tests that need a database get a real one: `src/test/pglite.ts` boots an
in-process Postgres (PGlite), applies the migrations in `drizzle/`, and hands
back a drizzle client. Point `~/server/db` at it with `vi.mock` when the code
under test imports `db` directly.

## Pull requests

Before opening every pull request, run `/code-review` on the change in a
fresh subagent — one that has not seen the work, so the review is not anchored
on the author's reasoning. Fix what it finds, or say in the pull request why a
finding was left, before opening it.

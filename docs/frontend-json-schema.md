# Frontend JSON schema (version 2)

Applies to `frontendAnalysis[]`, `clientExtensions[].frontendFiles[]` and `moduleAnalysis[]`.
The `javaAnalysis` section is **not** affected by anything in this document.
The same rules are emitted in the JSON itself as `frontendSchema.conventions`.

## 1. Omission semantics (read this first)

| Situation | How it appears |
|---|---|
| value is `null`, `""`, `[]`, `{}` | field omitted |
| boolean `false` | field omitted — **a missing boolean means `false`** |
| boolean `true` | always written (never implicit) |
| numbers, including `0` | always written |
| strings, including `"0"` and `"false"` | always written (they are source text, e.g. a `useState(false)` initial value) |
| file analyzed, nothing found | entry contains only `filePath` |
| file analysis failed | `"failed": true` and `errorMessage` (instead of `successful`, because `false` would be omitted) |
| file not analyzed | file absent |

Rules are attached to the frontend model classes with
`@JsonInclude(value = CUSTOM, valueFilter = FrontendOmit.class)`; Java model classes do not use them.

## 2. Functions — `functionAnalysis.functions[]` (canonical, one record per function)

| field | meaning |
|---|---|
| `id` | unique within the file: `Parent.name`; anonymous: `Parent.<callback@line:col>` / `<anonymous@line:col>`; colliding names get `@line:col` |
| `name` | absent for anonymous functions |
| `kind` | `DECLARATION`, `EXPRESSION`, `ARROW`, `METHOD`, `GETTER`, `SETTER`, `CONSTRUCTOR` |
| `async`, `generator`, `exported` | omitted when false |
| `parameters[]` | `name`, `kind` (`OBJECT_DESTRUCTURING` / `ARRAY_DESTRUCTURING`), `properties` (as written: `a: b`, `c = 3`, `...rest`), `type` (TS), `defaultValue`, `rest`, `access` (TS constructor parameter properties). A destructured parameter has **no name** — it is never invented |
| `returnType` | TS annotation text |
| `parent` | id of the enclosing function |
| `component` | React component that owns the function |
| `callbackOf` | callee text when passed directly as an argument (`items.map`, `useEffect`) |
| `calls` | distinct callee expressions made directly by this function |
| `reads` / `writes` | state variables / props consumed; state variables updated via setters or `dispatch` |
| `source` | `startLine`, `endLine` |
| `flow[]` | ordered steps (below); at most 120 per function, `omittedSteps` counts the rest |

Flow step `op`: `call` (`await` flag, `into` = binding receiving the result, `fn` = callback ids), `state` (setter call; `state` is the state variable, `expr` the new value), `assign`, `if` (`expr` = condition, `then`, `else`; also used for `a && b()` and ternaries), `switch` (`cases[]`), `loop` (`expr` = loop header, `body`), `try` (`body`, `param`, `catch`, `finally`), `throw`, `return`, `await`, `fn` (nested function declared here).

Expressions are source text with whitespace collapsed, cut at 160 chars with `…`.
Inside expressions `<fn ID>` is a nested function and `<JSX>` a JSX tree.
Declarations `const x = literal` are not steps; destructuring and ternary initializers are.

## 3. React / API — `reactAnalysis`

Functions are never repeated here; `function`, `owner` and handler `function` values are function ids.

* `components[]`: `name`, `kind`, `exported`, `defaultExport`, `function`, `props`, `state[]`, `handlers[]` (DOM events → function id or expression), `renders[]` (child component + `name=expression` props; `key`, `ref`, `className`, `style`, `data-*`, `aria-*` skipped), `conditionalRendering[]`, `derived[]`.
* `hooks[]`: `arguments` are source expressions (`<fn ID>` callback, dependency array as written).
* `customHooks[]`, `routes[]`, `navigations[]`, `routerHooks[]`, `axiosInstances[]`.
* `apiInteractions[]`: found in **any** function. `client`, `method`, `endpoint` (top-level string constants are resolved; otherwise the source expression), `dynamic` (unresolved `${…}` remains), `owner`, `headers`, `queryParams`, `body`, `result` (binding receiving the response), `responseHandling` (chained `.then/.json/...`), `errorHandling` (`try/catch` or `catch`; absent = none found statically), `line`. A member call such as `x.get()` counts only when the receiver is a known HTTP client/axios instance or the first argument is URL-shaped.
* `mounts[]`: module-load `createRoot().render`, `ReactDOM.render/hydrate`, `customElements.define`. `contexts[]`: `createContext`.

## 4. Imports / exports — `importExportAnalysis`

`structuredSpecifiers[].importedName` is absent when equal to `localName`. `loader` is absent for ES imports, `require` or `dynamic` otherwise. Default exports carry the local name in `names` when it is statically known.

## 5. Modules — `moduleAnalysis[]`

All paths are relative to `modulePath` (`modulePath + "/" + path` = repository path). Function references: `path#functionId`.

* Module roots come from configuration evidence only (`rootEvidence`): Client Extension directory, `package.json`, `build.gradle`, `bnd.bnd`; a file belongs to the nearest ancestor with evidence. Files without any evidence form module `"."` with no `rootEvidence`.
* `entryPoints[]`: `package.json` `main/module/source/browser/exports` and module-load mounts. Nothing is inferred from file names.
* `relationships[]`: `IMPORTS`, `REQUIRES`, `DYNAMIC_IMPORTS`, `RE_EXPORTS` (file → file) and `CALLS`, `RENDERS` (function → function, only when resolved through import bindings, following barrel re-exports up to 4 levels). `module` is set if the target is in another module; `names` lists imported symbols.
* `externalDependencies`: package names imported but not found in the analyzed files. `unresolvedImports`: relative imports that match no analyzed file and path-alias imports (`@/…`, `~…`, `#…`).
* `apiEndpoints[]`: `function` (`path#id`), `method`, `endpoint`, `client`.
* `roles`: `component`, `hook`, `context`, `api`, `routes` — only when AST evidence exists.

## 6. Known limits

Path aliases / tsconfig `paths` / bundler aliases are not resolved. CommonJS `module.exports` and object-literal getters/setters are not analyzed. `export default class` components are not detected. Calls through object members (`api.method()` where `api` is an imported object) are not resolved across files. SWC4J does not expose parent links reliably; analysis uses child traversal only.

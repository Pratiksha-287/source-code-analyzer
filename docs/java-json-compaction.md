# Java JSON compaction

Only `javaAnalysis` in the repository response is affected. Extraction (`JavaClassAnalyzer`, `DependencyExtractor`,
`JavaAnalysisService`) and the extraction models (`JavaClassInfo`, `JavaMethodInfo`, ...) are unchanged.
`RepositoryAnalysisResult.getJavaAnalysis()` still returns the complete extraction result for Java callers; it is just
not what is written to JSON. The response is produced by `JavaJsonCompactor` into `model/compact/*`.

## What changed in the JSON

| Property | Change | Why it is lossless |
|---|---|---|
| `classes[].annotationDetails` | **not written** | The extractor builds it from the same class, method, field and constructor annotations that stay in their own records (one entry per variable for multi-variable fields, as the field records are). It can be rebuilt as: class annotations → `CLASS`/className, method annotations → `METHOD`/methodName, field annotations → `FIELD`/fieldName, constructor annotations → `CONSTRUCTOR`/constructorName. |
| `classes[].dependencies[]` of type `IMPORT`, `WILDCARD_IMPORT`, `STATIC_IMPORT` | **not written** | Each is a repeat of an entry in `imports`. A record is dropped only if its type, name and `source` can be re-derived from the import (rules below) and it has no `injectionType`/`annotationName`; any other record stays. |
| `classes[].imports[].dependencyCategory`, `.lineNumber` | **added** (only on imports whose record was dropped) | The two values the dropped record held that `imports` did not. Same names and meaning as in `dependencies`. Not added when `analyzer.java-json.retain-import-details=false`. |
| `classes[].dependencies[].sourceFile` | written **only if it differs** from `classes[].fileMetadata.relativePath` | When absent it equals the enclosing class's `fileMetadata.relativePath`. |
| Exact duplicate dependency records | written once | Only when every property is equal. Records that differ in source, line, category, injection type or annotation are always kept; the extractor already de-duplicates on name+type+source+line, so this is a safeguard. |
| `classes[].relationships` | omitted when the class neither extends nor implements anything | It was an empty `{}`. |

Everything else (`methods`, `fields`, `constructors`, `fileMetadata`, `sourceLocation`, `annotations`, `modifiers`,
`totalJavaFiles`, `totalClasses`) is the same object as before. `static` / `wildcard` on imports are written when true and omitted when
false, as before. `lineNumber` is always written, including `0`.

### Re-deriving a dropped import dependency record

| import | type | `dependencyName` | `source` |
|---|---|---|---|
| plain | `IMPORT` | `importName` | `"Import: " + importName` |
| `wildcard` | `WILDCARD_IMPORT` | `importName` | `"Wildcard import: " + importName` |
| `static` | `STATIC_IMPORT` | `importName` without its last segment (owner class); the whole `importName` when `wildcard` | `"Static import: " + importName` |

`dependencyCategory` and `lineNumber` come from the import entry, `sourceFile` from the class.

## Switch

`analyzer.java-json.retain-import-details` (default `true`). `false` drops the import category and line number as well:
smaller, but classification and location of imports are then gone from the response.

## Not changed on purpose

`fileMetadata.fileName` (the last segment of `relativePath`) and `fileMetadata.fileType` (always `JAVA`) repeat per class;
`totalClasses` equals `classes.length`; `dependencies[].source` repeats the dependency name for some types.
These were not in scope and are untouched.

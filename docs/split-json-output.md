# Split JSON output

`analyzer.output.split-json.enabled=false` (default): the API returns the single complete JSON, unchanged.

`enabled=true`: the repository is analyzed once as usual, then the finished result is partitioned by folder and written to
`output-directory` (default `output/`): `repository-analysis.json` (main index) plus one file per configured group.
The API returns the main document.

```yaml
analyzer:
  output:
    split-json:
      enabled: true
      output-directory: output            # created if missing
      main-output-file: repository-analysis.json
      groups:
        - name: modules
          output-file: modules-analysis.json   # default: <name>-analysis.json
          description: Liferay modules         # optional
          paths: [modules]
        - name: selected-frontend
          output-file: selected-frontend.json
          paths: [client-extensions/dashboard, fragments/home]
```
Properties form: `analyzer.output.split-json.groups[0].name=modules`, `...groups[0].paths[0]=modules`, ...

## Rules
- Matching uses the repository-relative path each analysis item already carries (Java class `fileMetadata.relativePath`,
  Gradle `buildFilePath`, module `modulePath`, frontend/config `filePath`, client extension directory, frontend module `modulePath`).
- An item belongs to the group with the **longest** matching path, so `modules/employee` in one group and `modules` in another is
  valid: employee goes to the first, the rest of modules to the second. Identical paths in two groups: the later one is ignored (warning).
- Everything not matched stays in the main file, including repository info, the root Gradle file and root configuration files.
  `fileDiscovery` in the main file always counts the whole repository; a group file counts only its own files.
- Groups with nothing in them produce no file and no reference. Invalid groups/paths (blank name, duplicate name or file name,
  file name with directories, missing path, absolute path, path outside the repository, `.`) are skipped with a warning.
- If a group file cannot be serialized, that group is dropped and its analysis stays in the main file.
- Publishing: temp files, detail files moved in, main file last; files written by an earlier run that are no longer part of the output
  are removed (tracked in `.split-json-manifest`; other files in the directory are never touched).
- Paths written by `java.nio.file.Path` model fields (repository info, modules, Gradle) are serialized as file URIs containing the
  working directory; the writer removes that prefix so split files contain only relative paths.

## Navigation for an LLM
Read `repository-analysis.json` → find the group in `detailedAnalysisReferences` (`sourceFolders`, `analysisSummary`, `description`)
→ open `relativePath` (relative to the main file's directory). Each group file names its group (`detailedAnalysisGroup`) and the main file (`mainAnalysisFile`).

## Repository overview counts

Each `detailedAnalysisReferences[]` entry contains a compact `analysisSummary` intended for architectural inventory:

- `totalModules`: discovered Gradle modules in that group.
- `osgiModules`: discovered modules in that group that contain a `bnd.bnd` descriptor.
- `clientExtensions`: Client Extension descriptors analyzed in that group.
- `frontendModules`: frontend module-analysis results in that group (these are analysis results, not additional Client Extensions).
- `frontendFiles`: frontend files analyzed in that group.

Java class counts, Gradle build-file counts and configuration-file counts are deliberately excluded from this overview summary; they remain available in the detailed analysis sections. The reference-level `fileCountsByType` lists every file type of the group, including `JAVA`, `GRADLE` and `BND`; these are file-classification counts and are not part of `analysisSummary` or `repositorySummary`. Full file-type counts remain in each JSON document's `fileDiscovery` section.

Module discovery searches recursively below `modules/` for directories containing `build.gradle` or `build.gradle.kts`, while skipping the same generated/dependency directories excluded by repository scanning. A discovered module is counted as an OSGi module candidate when its directory contains `bnd.bnd`; this is a descriptor-based indicator, not a full runtime validation of the bundle.

## Fragments

A folder below `fragments/` that contains `fragment.json` is a fragment. Fragments are described once, in
`fragmentHierarchy` of the file that owns the `fragments` folder (each collection goes to the file whose configured path
contains it):

- grouping folders (collection, nested `fragments`) have `name`, `path`, `children`;
- fragment nodes (`"fragment": true`) also have `displayName` and `type` (from `fragment.json`), `files` (the files in the
  folder) and `hasLogic`.
- `hasLogic: true` means `index.js` has analyzable logic and `frontendAnalysis` holds an entry for `<path>/index.js`.
  Without it the fragment is markup and styles only; there is no `frontendAnalysis` entry and the documentation should
  not mention functions, props, hooks, API calls or exports.
- Identify a fragment by `path`; names repeat across collections.
- Script files of fragments that were analyzed without any finding are no longer written to `frontendAnalysis`.
- Folders with scripts but without `fragment.json` are not fragments; their analysis stays in `frontendAnalysis`.

## Repository-wide summary and supporting files

- The main file starts with `repositorySummary`: the real `totalFiles` of the repository plus every `analysisSummary` count of the referenced groups added up per key (for example `totalModules`, `osgiModules`, `clientExtensions`, `frontendModules`, `frontendFiles`, `fragmentCollections`). Only keys that exist in some group's `analysisSummary` appear. Nothing is analyzed again; it is a sum of numbers already in `detailedAnalysisReferences`.
- `fileDiscovery.fileCountsByType` (every file type, including `JAVA`, `GRADLE` and `BND`) is kept in the main file and in every detail file, and every reference's `fileCountsByType` lists all file types of its group as well.
- When every configured group has its own file, the main file does not carry the leftover `javaAnalysis` (for example `tools/`), `gradleAnalysis` and `configurationFiles` sections. Each detail file keeps its full sections.
- If no group is configured, or a group failed and fell back into the main file, the main file keeps the complete analysis sections.

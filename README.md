# Fluent App Conversion: Lessons Learned

The official ServiceNow documentation already has a complete, authoritative procedure for converting **any** existing scoped application into a version-controlled ServiceNow Fluent TypeScript source package using the official [`@servicenow/sdk`](https://www.npmjs.com/package/@servicenow/sdk) (Now SDK). Read that first; this doc does not repeat it:

- **[Convert an application with the ServiceNow SDK](https://github.com/ServiceNow/ServiceNowDocs/blob/australia/markdown/application-development/servicenow-sdk/convert-application-now-sdk.md)**: the exact `init` then `transform` then `build` then `install` procedure, real command syntax, and sample output.
- **[Authenticate to a ServiceNow instance with the ServiceNow SDK](https://github.com/ServiceNow/ServiceNowDocs/blob/australia/markdown/application-development/servicenow-sdk/authenticate-instance-now-sdk.md)**
- **[Build and install an application with the ServiceNow SDK](https://github.com/ServiceNow/ServiceNowDocs/blob/australia/markdown/application-development/servicenow-sdk/build-deploy-application-now-sdk.md)**
- **[ServiceNow SDK CLI reference](https://github.com/ServiceNow/ServiceNowDocs/blob/australia/markdown/application-development/servicenow-sdk/servicenow-sdk-cli-commands.md)**: every command and flag, including the `--reinstall` deletion warning.

This doc only covers what those official docs **don't** address: reconciling the same app exported from two different instances, and the in-platform alternative to the CLI. When resolving build errors for a specific component type (actions, subflows, AI agents, tables, etc.), consult the [servicenow.github.io/sdk API reference](https://servicenow.github.io/sdk/category/api-reference), the typed source of truth for each Fluent construct.

Two things worth double-checking as you go:
- **XML wins over Fluent on conflict.** This is explicitly called out in [`developing-apps-guide`](https://servicenow.github.io/sdk/guides/developing-apps-guide): "Records that exist as both a fluent entity (`.now.ts` file) and an XML file in `metadata` will use the XML version on `build`. Remove converted XML files to avoid conflicts." Easy to miss since it's not in the step-by-step `convert-application-now-sdk.md` procedure, only in the separate developing-apps-guide, but it's documented, not a hidden gotcha.
- **Not everything converts.** Metadata Snapshots (`sys_metadata_link`) and UX Assets (`sys_ux_lib_asset`) can't be represented as Fluent and are left behind as XML in `metadata/` regardless. That `metadata/` directory is not gitignored by default in the standard SDK scaffold, so any leftover XML gets committed to version control along with your Fluent source, not silently dropped.

## If You're Merging Configuration From Multiple Instances

If the same application scope has been independently developed on more than one instance (for example, a shared base app with separate teams adding to it), export and convert each one independently first, following the official procedure linked above. This is not a `git merge`, and standard git tooling does not apply, for two concrete reasons:

- **There's no shared history to merge against.** Each instance was independently `init`ed and `transform`ed from scratch, so the two resulting trees have no common ancestor commit. `git merge` and `git diff` operate on divergent history; there isn't any here, so you have to build your own comparison rather than relying on git's merge algorithm.
- **The unit of comparison is record identity, not file text.** Every Fluent record's real identity is its underlying `sys_id`, resolved through the `Now.ID['key'] → sys_id` mapping in `keys.ts` (see [`fluent-constructs.md`](https://github.com/ServiceNow/ServiceNowDocs/blob/australia/markdown/application-development/servicenow-sdk/fluent-constructs.md) and the [keys.ts reference](https://servicenow.github.io/sdk/config/keys-file)). Two `.now.ts` files can look totally different as text (different key names, different file layout) while representing the exact same `sys_id`, which a line-based diff would wrongly flag as a full rewrite. Conversely, two records that read almost identically in code can be different `sys_id`s if each instance created them independently. Reconcile by matching `sys_id`/`keys.ts` entries across the two exports, not by diffing the generated TypeScript as text.

Once you've matched records by identity, the two outcomes are:
- A `sys_id` present in only one export (safe to add, no overlap).
- A `sys_id` present in both but with different field values (requires a judgment call about which version to keep, or a case-by-case review).

Decide your merge approach *before* combining anything, and validate the merged result with its own clean build before installing it anywhere.

## In-Platform Alternative: No Local Machine Required

The entire official procedure linked above can also be done **entirely inside the browser**, without installing anything locally, using the **ServiceNow IDE**, a VS Code-for-the-Web experience built into the platform itself. It has full feature parity with the local SDK for this specific use case: application conversion and ServiceNow Fluent are both fully supported.

Inside the ServiceNow IDE, the equivalent of `init` plus `transform` is a single Command Palette action: **"Fluent: Convert a scoped app to Fluent"**. Select the application, and it pulls the configuration down as raw metadata, which you can then convert directory by directory (or file by file) into Fluent code by right-clicking and choosing **"Convert directory to Fluent"**. Build, install, and verify work the same way from within the IDE.

Choose the local SDK when you want offline work, scripting, or to process/compare multiple exports programmatically (as in the multi-instance merge scenario above). Choose the in-platform IDE when you want zero local setup and real-time collaboration with other developers viewing the same instance.

**Reference:** [`building-applications-source-code.md`](https://github.com/ServiceNow/ServiceNowDocs/blob/australia/markdown/application-development/building-applications-source-code.md) (feature comparison table between the two environments)

> Note: some ServiceNow Community reports indicate the "Fluent: Convert a scoped app to Fluent" command can fail to appear in the Command Palette until the `sn_glider.ide_fluent_admin` role is assigned and you log out/in, or until a keyboard shortcut is bound to it once. If the command is missing, check your role assignment first.

## Using This Responsibly

This process results in real, potentially irreversible changes to a live ServiceNow instance's application data once you reach the install step. Before following the official procedure against any instance that matters:

1. Read the referenced documentation topics directly, in full, before running anything.
2. Always try this against a non-production/developer instance first.
3. Always get a clean build with no errors before ever attempting an install.
4. Be aware that `install --reinstall` removes on-instance metadata that isn't present in your local package. Understand exactly what any flag you use does before using it.
5. If you don't fully understand what a build error or install warning means, stop and look it up rather than proceeding on a guess.

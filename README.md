# Fluent App Conversion: Lessons Learned

The official ServiceNow documentation already has a complete, authoritative procedure for converting **any** existing scoped application into a version-controlled ServiceNow Fluent TypeScript source package using the official [`@servicenow/sdk`](https://www.npmjs.com/package/@servicenow/sdk) (Now SDK). Read that first; this doc does not repeat it:

- **[Convert an application with the ServiceNow SDK](https://github.com/ServiceNow/ServiceNowDocs/blob/australia/markdown/application-development/servicenow-sdk/convert-application-now-sdk.md)**: the exact `init` then `transform` then `build` then `install` procedure, real command syntax, and sample output.
- **[Authenticate to a ServiceNow instance with the ServiceNow SDK](https://github.com/ServiceNow/ServiceNowDocs/blob/australia/markdown/application-development/servicenow-sdk/authenticate-instance-now-sdk.md)**
- **[Build and install an application with the ServiceNow SDK](https://github.com/ServiceNow/ServiceNowDocs/blob/australia/markdown/application-development/servicenow-sdk/build-deploy-application-now-sdk.md)**
- **[ServiceNow SDK CLI reference](https://github.com/ServiceNow/ServiceNowDocs/blob/australia/markdown/application-development/servicenow-sdk/servicenow-sdk-cli-commands.md)**: every command and flag, including the `--reinstall` deletion warning.

This doc only covers what those official docs **don't** address: reconciling the same app exported from two different instances, and the in-platform alternative to the CLI. When resolving build errors for a specific component type (actions, subflows, AI agents, tables, etc.), consult the [servicenow.github.io/sdk API reference](https://servicenow.github.io/sdk/category/api-reference), the typed source of truth for each Fluent construct.

Two things worth knowing before you start, that aren't emphasized in the official procedure:
- **XML wins over Fluent on conflict.** If a metadata record exists as both raw XML in `metadata/` and converted Fluent code in `src/fluent/generated/`, the XML version takes precedence at install time. Remove the XML once it's converted, or your Fluent edits will be silently ignored.
- **Not everything converts.** Metadata Snapshots (`sys_metadata_link`) and UX Assets (`sys_ux_lib_asset`) can't be represented as Fluent and are left behind as XML in `metadata/` regardless. That `metadata/` directory is not gitignored by default in the standard SDK scaffold, so any leftover XML gets committed to version control along with your Fluent source, not silently dropped.

## If You're Merging Configuration From Multiple Instances

If the same application scope has been independently developed on more than one instance (for example, a shared base app with separate teams adding to it), export and convert each one independently first, following the official procedure linked above. Then compare the two resulting source trees to identify:
- Content that exists in only one of them (safe to add, no overlap).
- Content that exists in both but has different values (requires a judgment call about which version to keep, or whether to review each case individually).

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

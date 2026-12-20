# K2view Fabric Project

This is a K2view Fabric implementation project, developed in K2view Studio (k2Studio). This file follows the
[AGENTS.md](https://agents.md/) standard: AI agents read it as context for this project. It starts as the Studio's
default description of a Fabric project — add your team's own conventions, naming rules and workflows below.

## How changes take effect

- The project files are the source; Fabric runs what is **deployed**. Most changes take effect in Fabric only after
  they are deployed from the Studio — saving a file is not enough.
- Java is compiled automatically on save by the Studio's Java language server; compile errors appear as diagnostics.
  No manual build command is needed during normal development.

## Project Structure

- **Implementation/LogicalUnits**: one folder per Logical Unit (aliases: LU, LU type, LUT, Data Product). An LU holds
  the definitions for integrating data from source systems, processing and governing it, storing it and delivering it.
  It is the prototype from which LU Instances (LUIs) are created. Each LU folder contains:
  - **vdb.k2vdb.xml**: the LU schema — the design of the Data Product's dataset: its tables, their relations,
    population flows, synchronization rules and other business definitions
  - **Tables**: LU table definitions (`*.k2table.xml`) and their population flows (`*.population.flow`)
  - **Broadway**: Broadway flows and actors — the flow-based data processing used for table population,
    transformations and business logic
  - **Java**: Java source code (`src` and `resources`)
  - **graphit**: Graphit files — response documents (JSON, XML or CSV) for web services and other uses, built with
    minimal coding
  - **Mtable**: MTables — CSV files loaded as in-memory lookup tables
  - **EntityInclusion**: instance groups — predefined sets of LU instance IDs, selected by an SQL query
  - **IidFinder**: Instance ID finder configurations
  - **SecurityProfiles**: security and access control profiles
  - **Views**: LU view definitions
  - **Templates**: Handlebars templates
  - **reports**: report configurations
  - **web**: web app folders
- **Implementation/LogicalUnits/k2_ref**: a special LU folder for reference (common) tables used by other LUs. Same
  layout as a regular LU, without vdb.k2vdb.xml, EntityInclusion, SecurityProfiles and Views.
- **Implementation/LogicalUnits/k2_ws**: a special LU folder for web services, with Broadway, graphit, Java, reports,
  Templates and web.
- **Implementation/SharedObjects**: objects shared by all LUs, references and web services:
  - **Broadway**: shared Broadway flows and actors
  - **Java**: shared Java code (`src` and `resources`)
  - **Interfaces**: interface definitions — **Databases** (JDBC interfaces), **GenericInterfaces** (non-DB interfaces)
    and **Discovery** (files of the Catalog discovery module)
  - **InterfaceTypes**: custom interface types — **DatabaseDrivers** (new JDBC drivers) and **GenericTypes** (new
    generic interface types)
  - **Environments**: `Environments.k2fabEnv.xml` — the environments, each with its overridden interface and global
    values
  - **Templates**: shared Handlebars templates
- **lib**: Java libraries the project needs that the product does not provide, such as utility JARs or JDBC drivers.
  JARs directly under `lib` are on the Java classpath; JARs in its subfolders are loaded dynamically and are not —
  each subfolder holds the JDBC driver of a project-defined database type.
- **project-resources**: miscellaneous resource files and folders.
- **extensions**: source code of the project's own Studio (VS Code) extensions, when the project has any.
- **`<project_name>.k2proj`**: the project name, version and other metadata.
- **java-dependencies.xml**: third-party Java dependencies in Maven format — used only to download them, not in the
  build.
- **installed_extensions.json**: the installed K2 Exchange extensions, with their artifact paths and checksums.
- **.theia**: the project's Studio settings and launch configurations. **.studioWeb** is the Java build output
  (`.studioWeb/java/bin`); it is generated and git-ignored — never edit or search it.

Broadway, graphit, Java (`src`/`resources`) and project-resources can have nested folders.

## Java

- LU packages: `com.k2view.cdbms.usercode.lu.<LU_NAME>` (e.g. `com.k2view.cdbms.usercode.lu.Customer`).
  Shared packages: `com.k2view.cdbms.usercode.common.*`.
- Each LU has a `Globals.java` class extending `SharedGlobals`.
- An LU cannot reference another LU's Java code — code used by more than one LU belongs in SharedObjects.
- The classpath is set by `java.project.referencedLibraries` in `.theia/settings.json`: the Fabric product JARs
  (`<FABRIC_HOME>/fabric/lib/fabric`, `<FABRIC_HOME>/fabric/lib/provided`) and the project's `lib/*.jar`.
- The Studio manages the Java source paths itself, from the LUs visible in the workspace.

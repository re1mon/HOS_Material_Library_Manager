# HOS Material Library Manager

HOS Material Library Manager is a Houdini Digital Asset that reads a USD material library and its associated material and thumbnail references. It scans the library, finds the material assets, and generates visual previews so artists can browse the collection instead of opening USD files one by one.

After processing the library, it can organize the results into collections, synchronize those collections and thumbnails with ODTools, and provide optional maintenance controls for related RAT and EXR files.

## The tool at a glance

This is the HOS Material Library Manager interface inside Houdini. The main controls keep the workflow in one place: choose the library, define exclusions, set the collection depth, generate thumbnails, synchronize the asset library, and optionally run maintenance checks.

![HOS Material Library Manager interface](Images/HOS_Material_Library_Manager_UI.png)

## The result

The goal is a material library that is easier to browse visually. Instead of opening files one by one to remember what they contain, artists can scan the generated previews and choose a useful starting point for look development.

![Material library thumbnail capture](Images/HOS_Material_Library_Thumbnails.png)

## Why use it?

A material library is only useful when artists can quickly find the right material and understand what they are looking at. As a library grows, checking USD files, keeping collections organized, and creating previews can become repetitive work that is easy to do inconsistently.

HOS Material Library Manager gives that work a repeatable place inside Houdini. You point it at the material-library workflow, let it help discover and validate the available USD materials, organize the results, and generate thumbnails for easier browsing.

In practical terms, it can help you:

- understand what material assets are available in a library;
- identify materials that need attention before they reach a look-development or Solaris workflow;
- keep material collections and thumbnail previews organized;
- reduce repeated manual setup when a library changes; and
- give artists a clearer visual starting point when choosing materials.

The intended workflow is simple: inspect the library, process it, review the results, and then decide whether to synchronize or use the outputs in a project. It supports the workflow; it does not replace checking the generated USD files or maintaining project backups.

## Workflow at a glance

```mermaid
flowchart LR
    A[USD Material Library] --> B[Library Directory]
    B --> C[Ignored Folders]
    C --> D[Collection Depth]
    D --> E[Generate Thumbnails]
    E --> F{Use ODTools?}
    F -->|Yes| G[Synchronize Asset Library]
    F -->|No| H[Review Results]
    G --> H

    H --> I[Optional Maintenance]
    I --> J[Remove RAT / EXR]
    J --> K[Analyze Selected Files]
    K --> L[Clean Selected Files]
```

## Installation

1. Start Houdini.
2. Open **Assets > Install Asset Library**.
3. Select `HDA/HOS_Material_Library_Manager.hdalc`.
4. Choose the installation option appropriate for your Houdini environment.
5. Accept the installation and refresh the operator list, or restart Houdini if the asset does not appear immediately.

## Basic usage

1. Create a material-library manager node from the Houdini network editor's TAB menu.
2. Set **Library Directory** to the root folder that contains the USD material library you want to process. Choose the library folder itself, not an entire drive.
3. Configure the discovery settings:
   - **Ignored Folders** adds one or more folders that should be skipped. Click the multiparm add button to create an **Ignore Folder #** entry, then choose the folder or enter a supported wildcard path.
   - **Collection Depth** controls how deeply the asset searches for collection association files. It accepts values from `0` to `3`; start with the default value and increase it only when your library stores collections deeper in its folder structure.
4. Generate thumbnails using the buttons on the asset:
   - **Dirty All Work Items** marks the internal work items for recooking when you need to force a fresh run.
   - **Generate Thumbnails** starts the thumbnail-generation workflow. The HDA uses the configured Houdini/Karma workflow internally; you do not need to launch a separate Karma process for this step.
5. If you use ODTools, click **Synchronize Asset Library** after reviewing the library settings. This discovers eligible `OD_Thumbnail_Associations.txt` files, registers missing collections, and associates the generated thumbnails with the asset library.
6. Review the results before using them in a project. Check the generated thumbnails, collection structure, and USD material files before synchronizing or cleaning anything.

### Optional library maintenance

The **Library Maintenance** controls are separate from thumbnail generation:

1. Enable **Remove RAT Files** and/or **Remove EXR Files** to select the file types for analysis.
2. Click **Analyze Selected Files** and review the report.
3. If the report is correct and the files are no longer needed, click **Clean Selected Files** to permanently remove the selected files.

Keep an independent copy of the material library before using the maintenance controls. The exact results depend on the folder structure and files in the selected library.

## Optional ODTools synchronization

If ODTools is already part of your Houdini workflow, it may be used for synchronization around the material-library process. ODTools is optional, is not included in this package, and is not required for the basic HDA installation.

Verify paths and synchronization targets before running a batch operation. A synchronization step can change or replace files outside the HDA itself.

## Permanent deletion risks

Some material-library cleanup or synchronization workflows can remove files permanently. Before running any operation that may delete or overwrite data:

- Work on a copy of the material library.
- Confirm the source and output paths.
- Keep an independent copy outside the release folder.
- Test with a small sample first.
- Inspect the resulting USD files and thumbnails before scaling up.

## License

This distribution is released under the MIT License. See [LICENSE](LICENSE).

The license applies only to content owned by the project author. It does not grant rights to Houdini, SideFX, ODTools, third-party libraries, or third-party material assets.


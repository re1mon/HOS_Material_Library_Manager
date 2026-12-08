# HOS Material Library Manager

HOS Material Library Manager is a Houdini Digital Asset for organizing USD material-library workflows, including material discovery, validation, collection management, and thumbnail generation.

This is the V2.2 distribution package. The package contains the tested HDA and release documentation only. Backups, HIP scenes, experimental copies, and development files are intentionally not part of the release payload.

## Release contents

```text
Distribution/
├── README.md
├── CHANGELOG.md
├── .gitignore
└── HDA/
    └── HOS_Material_Library_Manager.hdalc
```

The `HDA/backup/` directory may exist in the local working folder for recovery, but it is excluded from the release repository.

## Requirements and tested environment

- Houdini 22.0.466 Indie — tested environment
- USD material-library inputs suitable for the workflow
- Karma for thumbnail rendering, where thumbnail generation is used
- Optional: ODTools, only if you already use it for material-library synchronization

The HDA does not require ODTools for its basic installation. ODTools synchronization is an optional workflow and has not been treated as a bundled dependency.

Compatibility with other Houdini versions, Houdini Apprentice, Houdini Core, Houdini FX, other license types, or other renderers has not been verified. Treat those combinations as untested until checked in Houdini.

## Installation

1. Start Houdini 22.0.466 Indie.
2. Open **Assets > Install Asset Library**.
3. Select `HDA/HOS_Material_Library_Manager.hdalc`.
4. Choose the installation option appropriate for your Houdini environment.
5. Accept the installation and refresh the operator list, or restart Houdini if the asset does not appear immediately.

Do not install one of the files in `HDA/backup/`. Those files are recovery copies, not release builds.

## Basic usage

1. Create a material-library manager node from the Houdini network editor's TAB menu.
2. Set the material-library location and output locations using the parameters exposed by the installed asset.
3. Configure the material discovery, validation, collection, and thumbnail options needed for the current project.
4. Use Karma when generating thumbnails.
5. Review the generated material and thumbnail outputs before synchronizing or deleting any source data.

The exact parameter names and available controls are defined by the installed HDA version. Keep source material libraries backed up before running a large or destructive operation.

## Optional ODTools synchronization

If ODTools is already part of your Houdini workflow, it may be used for synchronization around the material-library process. ODTools is optional, is not included in this package, and is not required for the basic HDA installation.

Verify paths and synchronization targets before running a batch operation. A synchronization step can change or replace files outside the HDA itself.

## Permanent deletion risks

Some material-library cleanup or synchronization workflows can remove files permanently. Before running any operation that may delete or overwrite data:

- Work on a copy of the material library.
- Confirm the source and output paths.
- Keep an independent backup outside the release folder.
- Test with a small sample first.
- Inspect the resulting USD files and thumbnails before scaling up.

The `HDA/backup/` directory is not a substitute for an independent project backup and is not part of the release package.

## License

No license has been selected for this distribution. Do not assume that the repository grants redistribution, modification, or commercial-use rights until a license is explicitly added by the author.

## Status

V2.2 has been tested in Houdini 22.0.466 Indie with Karma. Compatibility outside that environment remains untested. This README documents the release package and does not replace validation in the target Houdini project.

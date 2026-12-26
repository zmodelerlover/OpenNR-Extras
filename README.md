# OpenNR-Extras

The second copy of the two lists that the [OpenNR Installer](https://github.com/zmodelerlover/OpenNR-Installer) reads. The first copy is in the Hugging
Face dataset `zmodelerlover/amd-nr`; the installer comes here when that one does not answer.

| File | What |
|---|---|
| `payload.json` | every file the installer can download: address, size and SHA-256, for each version |
| `api-db.json` | what is known about each game: graphics API, notes from the OptiScaler wiki. From PCGamingWiki (CC BY-NC-SA 3.0) and the OptiScaler wiki |

There is no code here, and no file of a mod or a game.

## Changing them

Don't edit them by hand. The scripts in `tools\` of the installer repository write both, and `payload/README.md` there explains every field.
`RELEASING.md` there has the order of a release.

- Both files must be **the same, byte by byte**, in three places: here, in the Hugging Face dataset, and inside the installer.
- Change this copy last, after the files it names are online.
- Never change the bytes behind a version that is already published. New bytes need a new version.

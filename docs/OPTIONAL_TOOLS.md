# Optional tools

Some specialists can use software that not everyone has or wants. A missing tool
must **never block the work**, and nothing gets installed without the user asking.

## The setting

Each person's choice lives in `/home/felip/projetos/forge/.local/tools.conf`, which
is git-ignored. One line per tool:

```
blender: on
```

- `on` — use it.
- `off` — the person doesn't want it. Don't use it, don't offer it again.
- File or line missing — check whether it exists (`command -v blender`). If it does,
  use it. If not, mention once that it's optional and how to install it, then
  continue with the alternatives.

## 3D printing notes

Used by the print team (`print-director`, `cad-modeler`, `slicer`, `print-qa`,
`print-diagnostics`). Not software: a folder with the person's own printing knowledge
(printer and slicer, approved profiles, filament slots, a checklist of lessons, prices).

```
print3d-notes: /path/to/notes-folder
print3d-checklist: /path/to/notes-folder/lessons.md
print3d-scripts: /path/to/folder-with-the-users-generators
```

Only the first is needed; the other two say which file is the lessons checklist and where
the person's own 3MF/text/checker scripts are.

The agents read the folder's index and lessons file before each piece, and
`print-diagnostics` writes new lessons into it. Without the line they ask once, and
without notes they ask for the printer, nozzle, slicer and filament before assuming.
The notes outrank `docs/playbooks/3d-printing.md` where they disagree.

## Blender

Used by `3d-artist`. To install on Linux or WSL, no admin needed:

```bash
./scripts/install-blender.sh
```

To turn it off: put `blender: off` in the file above.

**Without Blender,** `3d-artist` still works: it builds in Three.js (real geometry,
camera and light, usable by `motion`), works from a model the user supplies
(`.glb`, `.gltf`), or writes a ready-to-paste prompt for a generated image. It says
which of these it's doing and what is lost.

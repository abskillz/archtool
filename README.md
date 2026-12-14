# ArchTool for Revit 2023

Releases of the **ArchTool** add-in for Autodesk Revit 2023. This repository holds only the installer packages. The source is kept privately.

## Install

1. Close Revit 2023.
2. Download `ArchTool-Setup.exe` from the [latest release](https://github.com/abskillz/archtool/releases/latest).
3. Run it and click **Install**. (Or unzip `ArchTool-Revit2023.zip` and run `Install.bat`.)
4. Start Revit 2023, click **Always Load**, and open the **ArchTool** tab.

## Update

Click **Update** on the ArchTool tab. It checks this repository for a newer release, checks the download's SHA-256, and installs it when you close Revit. You can also just run `Install.bat` from a newer zip.

## Sign-in

The first time you use an ArchTool command, a window titled *Sign in to Prodigy plugins* shows a code. Approve it in the Prodigy portal. After that the computer stays linked and works offline for a while.

## Tools

| Panel | Button | What it does |
|---|---|---|
| Views & Sheets | Room Views & Sheets | Cropped plan, ceiling plan, 4 interior elevations and a sheet per room |
| Finishes | Wall Finishes / Skirting | Finish walls and skirting along room boundaries, broken at doors, starting on top of the ArchTool floor |
| Finishes | Flooring | Layered tile floor per room (tile, adhesive, membrane, screed) on the structural slab; click drain points to get openings, drain covers and falls at your slope % |
| Finishes | Update Drains | Move or add drains; redoes openings, falls and cover heights |
| Annotation | Dimension Rooms | Room dimensions in plans; widths, openings and heights in elevations |
| Annotation | Tag Plans / Ceilings / Elevations | Tags with leaders and no overlaps, including linked MEP models |
| Ceilings | Ceiling Framing | Primary and furring channels, butterfly clips, wall angles and hangers (or grid tees and wires) as separate editable Structural Connection families, plus a quantities CSV |
| ArchTool | Update | Installs the latest release from this repository |

## Uninstall

Run `Uninstall.bat` from the zip.

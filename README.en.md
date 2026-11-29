# Topografía: a surveying workbench for FreeCAD

[Español](README.md)

Draw open lines (roads, paths, axes) and closed parcels from survey points, and read their lengths, area and perimeter. The interface is in Spanish.

> Version 1.0.0. Parts of the interface, including box selection, plan printing scale, curves and subdivisions, still need manual testing in FreeCAD. It does not replace surveys, checks or plans signed by a professional.

## Features

- Import points from CSV/TXT and Sight Survey TXT/ASC reports.
- Add points by coordinates, or by bearing/azimuth and distance.
- Draw open lines and closed parcels; measure sides, bearings, area and perimeter.
- Export plans to PDF, SVG and DXF.
- Terrain tools: TIN surface, contours, profiles, and cut and fill.

## Limitations

- Planar coordinates in metres (Easting/X, Northing/Y). No CRS is assigned or transformed.
- Arcs in imported files are detected but not converted. Binary XYZ/ZAK files are not supported.

## Install

Requires FreeCAD 1.0 or later.

1. In FreeCAD's Python console, run `import os; print(os.path.join(App.getUserAppDataDir(), 'Mod'))` and create that folder if needed.
2. In a terminal inside that folder, run `git clone https://github.com/Ricky06202/freecad-topografia.git`.
3. Restart FreeCAD and choose **Topografía** in the workbench selector.

## Quick check

Choose **Crear parcela** (create parcel) and paste:

```csv
Punto,Este,Norte,Cota
P1,500000,900000,0
P2,500010,900000,0
P3,500010,900005,0
P4,500000,900005,0
```

**Medir parcela** (measure parcel) should report an area of 50 m² and a perimeter of 30 m.

## Contributing

Report bugs in [issues](https://github.com/Ricky06202/freecad-topografia/issues), in Spanish or English, with your FreeCAD version and sample data that contains no client information. Run the tests with `python -m unittest discover -s tests`.

## License

[LGPL-2.1-or-later](LICENSE). Copyright © 2026 Ricardo Sanjur.

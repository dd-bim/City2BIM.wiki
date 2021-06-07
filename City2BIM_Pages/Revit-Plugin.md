Welcome to the pages of the Revit plugin **City2BIM** of the HTW Dresden!

## Overview

![Overview](Resources/City2BIM/General/3d_overview.png)

**Plugin** for **Autodesk Revit** for *georeferencing* and *linking geodata* in Revit. 

We Support:

- **Georeferencing** of BIM projects, including calculation from WGS84 to UTM national coordinates (official systems in germany)
- Import of **terrain data** (grid files)
- Import of **city models** via *server request* or *file-based* 
- Import of **ALKIS** data (german standard for parcels, usage, building contours) 
- Import of **Urban development planning** (Notice: german standard; "XPlanung")
- ~~Import of **Survey data**~~ (DXF files; work in progress)
- ~~Import via **DataCat**~~ (work in progress)
- IFC Export (work in progress)

## User documentation

For a better overview we have small information pages (GitHub Wiki) on the following topics:

- [Installation instructions](City2BIM-Installation) (A short overview about the installation of the whole plugin)
- [Plugin - Surface overview & recommend a work flow](City2BIM-Overview)
  - [Georeferencing tool](City2BIM-Georeferencing)
  - [Import of terrain data (DTM2BIM)](DTM2BIM-Overview)
  - [Import of city models (City2BIM)](City2BIM-Tool-Overview)
  - [Import of AKLIS data (ALKIS2BIM)](ALKIS2BIM-Overview)
  - [Import of Urban development plan (XPlanung)](XPlanung-Overview)
  - [IFC Export](City2BIM-IFC-Export)
  - [DataCat (work in progress)](DataCat-Tool-Overview)
  - [Surveyorsplan2Revit](Surveyorsplan2Revit-Overview)

## Developer documentation
The Developer documentation provides important concepts and background information from a plugin development perspective. 

- Pages will follow soon...

  <br>

## Built With

-  .NET Framework and Visual Studio 2019

## Dependencies

*Note: below some links to other external pages!*

- [City2BIM](https://github.com/dd-bim/City2BIM) for reading CityGml and ALIKS data
- [Project Nayuki](https://www.nayuki.io/page/convex-hull-algorithm) for Convex Hull calculation
- [GeograpicLib](https://geographiclib.sourceforge.io/) for conversion between WGS84-LatLon and UTM, scale and grid north calculation
- [GDAL](https://gdal.org/) for geospatial data processing
- [Serilog](https://serilog.net/) for Logging messages
- [Revit API](https://www.revitapidocs.com/) for import to Autodesk Revit (proprietary, not included in Download)
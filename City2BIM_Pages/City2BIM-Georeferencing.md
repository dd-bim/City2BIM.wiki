With the help of the **georeferencing functions**, a superordinate (or local) referencing is transferred to the Revit project.
The values to be set individually have an influence on various Revit parameters, which are explained in more detail below.

Further information on georeferencing in BIM and in particular in IFC (Level of Georeferencing) can be found [**here**](https://github.com/dd-bim/IfcGeoRef/blob/master/Documentation_v3.md) (link to GitHub repository). 
A tool for *checking* or *changing* the *georeferencing* in *IFC files* is also available there.

## Revit - Tool Overview

In Revit via the following icon ![Icon_GeoRef](Resources/City2BIM/Icons/georef.png) you can access our georeferencing tool.

The actual tool looks like this:

![GeoRefTool-Overview](Resources/City2BIM/GeoRef/georef_settings.png)

We support the following use cases:


- [Projected coordinates](#procoords)
- [Elevation](#ele)


---

### <a name ="pjc"/>Projected coordinates

The input/ of the values has the following influence within the Revit project:

- Setting the project base point (Eastings, Northings)
- Storage of the coordinates as well as the data on rotation, scale and EPSG code as project parameters
- Consideration of the scale when importing geodata via the plugin (the scale is "calculated out", in Revit the scale is internally always equal to 1.000000)

Project base point coordinates, take over from:

- Eastings
- Northings
- Orthometric Height
- True North (adapted to Revit-XY)
<p align="center">
<img src="Resources/City2BIM/GeoRef/pbp_ENG.png" alt="ProjectBasePoint">
</p>

---

### <a name ="ele"/>Elevation

Possibility to enter a **project height**

- Setting the *project height* in the *project base point*





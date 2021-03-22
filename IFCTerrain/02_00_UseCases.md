# Use cases

This document provides description and explains the functionality of the IFCTerrain software tool. The main purpose of IFCTerrain is transforming terrain models of different data formats into IFC (Industry Foundation Classes), which is the common open data exchange format in BIM (Building Information Modeling).

[TOC]

## Usability of generated IFC files in other software

Keep in mind that IFCTerrain generates IFC files according to the specified standards of buildingSMART. Unfortunately not every software that works with IFC files is able to interpret these files completely. The following part contains information on how some available software can interpret IFCTerrain-generated IFC files.

### Revit

If you want to use the terrain data with correct coordinates it is important to place the "project base point" at the desired location (same as coordinate origin of IFCTerrain file) before importing the generated IfcTerrain file in Revit.

Furthermore Revit is currently <u>unable</u> to display *IfcTriangulatedFaceSet* entities.

### Solibri

Solibri generally imports almost all IFC information correctly, but is currently <u>unable</u> to display *IfcGeometricCurveSet* entities.




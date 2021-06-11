## Concept

The software supports the concept of different levels of georeferencing. This can be read in the following paper: [Paper](https://jgcc.geoprevi.ro/docs/2019/10/jgcc_2019_no10_3.pdf); [Presentation](https://dd-bim.org/wp-content/uploads/2020/02/DD-BIM-Arbeitstreffen-2018-06-07-Georef.pdf)

**IFCTerrain** supports [Level 30](#Level-30), [Level 40](#Level-40) and [Level 50](#Level-50).

![LoGeoRef_IFCTerrain](Resources/IFCTerrain/LoGeoRef_Overview.PNG) 

## Level 30

- Referencing in entity *IfcSite* by:
  - *IfcLocalPlacement*
  - *IfcAxis2Placement3D* (Location (XYZ), Axis, RefDirection)

**Graphical User Interface**

![LoGeoRef30_GUI](Resources/IFCTerrain/LoGeoRef40_GUI.PNG)

* Selection of *default*: place the coordinate origin in the middle of the total project area
* Selection of *user specific*: input X-, Y- and Z- values 



## Level 40

- Referencing in entity *IfcProject* by:
  - *IfcGeometricRepresentationContext* (include Rotation for True North)
  - *IfcAxis2Placement3D* (Location (XYZ), Axis, RefDirection)

**Graphical User Interface**

![LoGeoRef40_GUI](Resources/IFCTerrain/LoGeoRef40_GUI.PNG)



## Level 50

**Note**: Only available above IFC2x3!

- Referencing in entity *IfcProject* by:
  - *IfcGeometricRepresentationContext*
  - *IfcMapConversion* (Location (xyz), Axis, RefDirection and *Scale*)
  - *IfcProjectedCRS* (include metadata)
    - MapProjection (EPSG)
    - MapZone
    - MapUnit (IfcSIUnit)

**Graphical User Interface**

![LoGeoRef40_GUI](Resources/IFCTerrain/LoGeoRef50_GUI.PNG)
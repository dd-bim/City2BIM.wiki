## Concept

The software supports the concept of different levels of georeferencing. This can be read in the following paper: [Paper](https://jgcc.geoprevi.ro/docs/2019/10/jgcc_2019_no10_3.pdf); [Presentation](https://dd-bim.org/wp-content/uploads/2020/02/DD-BIM-Arbeitstreffen-2018-06-07-Georef.pdf)

**IFCTerrain** supports [Level 30](#Level-30), [Level 40](#Level-40) and [Level 50](#Level-50).

![LoGeoRef_IFCTerrain](Resources/IFCTerrain/LoGeoRef_Overview.PNG) 

## Settings (GUI)

![LoGeoRef UI](Resources/IFCTerrain/IFCTerrain_LoGeoRef_GUI.PNG)

- in general it is possible to choose different level (30/40/50)
- *switch* the input for **Orgin** between:
  - *Calculate from dataset* (default): place the coordinate origin 
  in the middle of the total project area (XY) (z will be set to: 0)
  - *Custom origin): input the wanted X-, Y- and Z- values 
- *enable* **rotation** to set a specific rotation (unit: deegres) (default: 0°)

## Level 30

- Referencing in entity *IfcSite* by:
  - *IfcLocalPlacement*
  - *IfcAxis2Placement3D* (Location (XYZ), Axis, RefDirection)

## Level 40

- Referencing in entity *IfcProject* by:
  - *IfcGeometricRepresentationContext* (include Rotation for True North)
  - *IfcAxis2Placement3D* (Location (XYZ), Axis, RefDirection)

## Level 50

**Note**: Only available above IFC2x3!

- Referencing in entity *IfcProject* by:
  - *IfcGeometricRepresentationContext*
  - *IfcMapConversion* (Location (xyz), Axis, RefDirection and *Scale*)
  - *IfcProjectedCRS* (include metadata)
    - MapProjection (EPSG)
    - MapZone
    - MapUnit (IfcSIUnit)



- in addition to Level 30/ 40: you can add:
  - scale (this means the geodetic scale!)
  - epsg code (to query the metadata):
  edit metadata via the button "edit metadata" the following metadata can be stored:

![LoGeoRef50 metadata](Resources/IFCTerrain/IFCTerrain_LoGeoRef_Metadata.PNG)
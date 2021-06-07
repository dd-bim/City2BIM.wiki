The following IFC schemas are supported by IFCTerrain. Here you get essential information related to the used schemas.

The main documentation of the IFC schema documentation can be found here: [buildingSMART](https://technical.buildingsmart.org/standards/ifc/ifc-schema-specifications/)

## IFC 2x3 (ISO/PAS 16379:2005)

We support the official version of IFC2x3, which can be read here: [IFC 2x3 - buildingSMART](https://standards.buildingsmart.org/IFC/RELEASE/IFC2x3/TC1/HTML/)

We already support in this version:

- the export of: 
  - STEP Physical File (SPF) (*.ifc)
  - Extensible Markup Language (XML) (*.ifcXML) ([Documentation - buildingSMART](https://technical.buildingsmart.org/standards/ifc/ifc-formats/)) (ISO 10303-28:2007)
- support shape representation (more information [here](Terrain-Models)): 
  - IFC**G**eometric**C**urve**S**et (GCS) 
  - IFC**S**hell**B**ased**S**urface**M**odel (SBSM) 



## IFC 4 ADD2 (ISO 16739-1:2018)

We support the official version of IFC4 ADD2, which can be read here: [IFC 4 ADD2 - buildingSMART](https://standards.buildingsmart.org/IFC/RELEASE/IFC4/ADD2/HTML/)

In this version we <u>add</u> the support of:

- the export of: **IFCGeographicElement** ([Documentation - buildingSMART](https://standards.buildingsmart.org/MVD/RELEASE/IFC4/ADD2_TC1/RV1_2/HTML/schema/ifcproductextension/lexical/ifcgeographicelement.htm))
- support shape representation (more information [here](IFCTerrain/Terrain-Models)): IFC**T**riangulated**F**ace**S**et (TFS)



## IFC 4.3 [WIP! currently not supported]

In the future we would like to support IFC4.3 as well. This is still in draft and can be read here: [IFC 4.3 - buildingSMART](https://standards.buildingsmart.org/IFC/DEV/IFC4_3/RC2/HTML/)

We want to add the support of the shape representation: IFCTriangulatedIrregularNetwork (more information 
[here - buildingSMART](https://standards.buildingsmart.org/IFC/DEV/IFC4_2/FINAL/HTML/schema/ifcgeometricmodelresource/lexical/ifctriangulatedirregularnetwork.htm) )



## Outlook

The following is planned in the future:

- export IFC-JSON-files 
- export ifcOWL (turtle and rdf based)
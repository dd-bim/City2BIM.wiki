## New GDAL Version
If a new GDAL Version shall be used, possible changes in the original GDALConfiguration.cs have to be ported to `City2RVT.utils.configureOgr()`. This method enables all GDAL related functionality inside the Revit Context. For building a new WiX Installer Project the GDAL-Directory must be harvested. You can use the following command: `.\heat.exe dir City2RevitProjectFolder\bin\Debug\gdal\ -srd -sreg -out City2RevitProjectFolder\CityBIM_Installer\gdal_harvest.wxs -dr GDALSub -cg GDAL_comGroup -gg -g1` for harvesting all files. Then put the content of this file as a new component group into `GDAL_Components.wxs` inside the `CityBIM_Installer` project

## External DataCatalog Connection / DataCat

The flowchart briefly summarizes how the (meta) information about IfcClassifications and IfcClassificationReferences are added during our Ifc-Export. 

![Ablauf zum Erstellen der IfcClassification](Resources/City2BIM/DataCat/IfcReferenceWorkflow.png)



## Overview on used Extensible Storage Schemas

### `CityGMLImportSchema`

| Fieldname                 | Fieldtype                | Explanation                                                  |
| :------------------------ | :----------------------- | ------------------------------------------------------------ |
| *NameOfImportedAttribute* | simple field<br />string | For every attribute a new field is created<br />All attribute values are stored as strings |



### `HTWDD_TerrainID`

| Field Name | Field Type                  | Explanation                                              |
| ---------- | --------------------------- | -------------------------------------------------------- |
| terrainID  | simple field<br />ElementId | Specifies the DTM that is used for draping GeoObjects on |



### `ExternalDataCatalogSchema`

| Field Name        | Field Type                                 | Explanation                                                  |
| ----------------- | ------------------------------------------ | ------------------------------------------------------------ |
| data              | map field<br />IDictionary<string, string> | key is name of selected subject<br />value is serialized JSON string of an Dictionary<string, string> containing property name and property value |
| ifcClassification | simple field<br />string                   | serialized JSON string containing the hierarchy for the IfcClassification |



### `GeoObjectUsageType`

For ALKIS and XPlanung a separate schema is created for each individual "Layer"

| Field Name                | Field Type               | Explanation                                                  |
| :------------------------ | :----------------------- | ------------------------------------------------------------ |
| *NameOfImportedAttribute* | simple field<br />string | For every attribute a new field is created<br />All attribute values are stored as strings |



### `HTWDD_RefPlaneSchema`

| Field Name                | Field Type                                    | Explanation                                                  |
| :------------------------ | :-------------------------------------------- | ------------------------------------------------------------ |
| RefPlaneElementIdToString | map field<br />IDictionary<ElementId, string> | stores ElementIds for Refplane and corresponding name of the imported ALKIS / XPlanung layer |


## Wix Installer Project
If a new Installer for a new Revit Version is needed the Wix Installer Project has to be build.
It is important to consider the following:
* The name of the Year-Directory must be adjusted to the desired Revit version year.
* If additional libraries or *.dlls are required for running the project, they must be added in the Product.wxs as a new Component.
* The UpgradeCode should never change for newer releases. The product id can be changed for new releases.

Useful Information in book: _WiX 3.6: A Developer's Guide to Windows Installer XML_

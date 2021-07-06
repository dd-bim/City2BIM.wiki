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


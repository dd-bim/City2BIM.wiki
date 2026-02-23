The IFCTerrainGUI application is for inexperienced users who have not worked with the converter before. In the following the **essential functions** are **listed** and **explained**.

**<u>Table of contents</u>**

- [**Workflow**](#workflow)
- [**Import settings**](#import)
  - [**LandXML**](#landXML)
  - [**CityGML**](#cityGML)
  - [**DXF** - Drawing Interchange File format](#dxf)
  - [**REB** data (formats DA45, DA49 _or_ DA58)](#reb)
  - [Elevation Grid (**xyz**|**txt**)](#grid)
  - [**Grafbat** (GEOgraf)](#grafbat)
  - ~~[**PostGIS** database](#postgis)~~
- [**Filter settings**](#filter)
- [**Export settings**](#export)
  - [**Ifc Version** & **Shape Representation**](#version&shape)
  - [Level of **Georeferencing**](#logeoref)
  - [**Metadata**](#metadata)
  - [JSON settings](#json)
- [**Logging**](#logging)

------


![IfcTerrain Main Window](Resources/IFCTerrain/IFCTerrainGUI_overview.PNG)

The main window of the **IFCTerrain** tool is separated in **import** and **export settings**.

## <a name="workflow"/> **Workflow**

The following workflow is recommended for conversion via GUI:

- Import Settings [file reader]:

  (1) **Select** the tab that contains their input record!

  (2) **Open** the file and make all settings (within the tab - window)

- Export Settings:

  (3) <u>IFC Schema / IFC Version</u> 

  - **Choose** your target scheme! (may the supporting functions are different)
  - If desired, switch the storage of the terrain to *IfcGeographicalElelment*. 

  (4) <u>IFC Shape Representation</u>

  - **Select** the *available* shape representation! 

  (5) <u>Level of Georeferencing</u>

  - **Choose** the Level of Georeferencing. 
  - Select the required settings (eg. default). 

  (6) <u>METADATA</u> 

  - Make the settings that you would like to use. 
  - Finally, you should set the wanted export
  
- **Logging**

  - Read the information in logging panel
  - Change verbosity level (if needed - mainly for developer important)

- **Target file location**

  (7) **Select** the storage location! 

  (8) **Select** via the drop - down menu the target - file format 
(*.ifc; *.ifcxml; *.ifczip) can be changed

- **Start**

  (9) **Start** conversion process. The "current" settings are used!

## <a name="import"/> **Import settings**

In the tool you can **navigate via the different tabs** which data format you want to read. The following data types can be read, as long as they **contain terrain information**:

### <a name="landXML"/> **LandXML**
LandXML-files, mainly used in surveying (infrastructure) context.

![LandXML import](Resources/IFCTerrain/IFCTerrain_LandXML.PNG)

- Import your LandXML file (note: xml-schema validation will not be checked!)
- *choose* if break lines shall be processed. These must be contained in the `<Breaklines>` tag. 
- **note**: by schema definition a landXML file has a left handed CRS! (you can change with the switch) 

### <a name="cityGML"/> **CityGML**

![CityGML import](Resources/IFCTerrain/IFCTerrain_CityGML.PNG)

- Import your CityGML file!

### <a name="dxf"/> **D**rawing **I**nterchange **F**ile format (**DXF**) 

Vector format, mainly used in CAD context. 

![DXF import](Resources/IFCTerrain/IFCTerrain_DXF.PNG)

- **Condition**: the layers must contain *points* or *faces (mesh)*. **Otherwise**: no conversion can be performed!
- **Open** the file and wait until all layers are listed up
- **Select** the layer in which the terrain information is stored 
- **Choose** between: *points* OR *faces* 
- if **break lines** are to be processed, this must be selected. 
Then **select** the *layer* in which the *break lines* are stored.

### <a name="reb"/> **REB data** (formats DA45, DA49 or DA58)

"Datenarten" - format, raster - format which contains layers

![REB import](Resources/IFCTerrain/IFCTerrain_REB.PNG)

- **Open** the file
- **Select** the horizon in which the terrain data is stored

### <a name="grid"/> **Elevation Grid**

**Grid**, specifically an elevation grid consisting of points and a regular size of the grid "tiles" (simple .xyz data format)

![Grid import](Resources/IFCTerrain/IFCTerrain_GRID.PNG)

- **Open** the grid file (you may have to distinguish between: *.xyz and *.txt when opening)


### <a name="grafbat"/> **Grafbat (GEOgraf)**

Project exchange format (*.out). Mainly used in GEOgraf A³ for project exchange. (Version independent!)
The official documentation can be found [here](https://vps2.hhk.de/geograf/Hilfe/GEOgraf/Anhang/Formatdokumentation/GRAFBAT_Format/GRAFBAT_Format.htm). (Only formatting according to this documentation is supported!)

![OUT import](Resources/IFCTerrain/IFCTerrain_Grafbat.PNG)

- **Open** the *.out - file!

- **Choose** how the file will be processed:

  - *faces* - The meshing is read! 
  - *points* - "artificial" calculation about the contained points 

- [Faces]: *decide* if just a specifc horizon should be processed and input via field
  
- [Points]: *Decide* which point species are to be processed

- Processing of **break edges** are available! Here a line type containing the break lines is still to be specified

### <a name="postgis"/> **~~PostGIS -currently removed~~**

Database - connection to an object-relational database and the PostGIS essay. (Other database types are not supported!)

![PostGIS Import](Resources/IFCTerrain/IFCTerrain_PostGIS.PNG)

- **Input** information to connect to a database (you can test the connection
 via the button). An account is (mostly) required that can send a SELECT command 
for an existing PostGIS database. 
  <u>Note</u>: no data such as passwords are stored by IfcTerrain! 
These are only required for establishing a database connection.

- **Choose** if you want to use *our template for a query* OR a *custom query*
- **Switch** the processing type *points* or *faces* 

- <u>Prepared query (template)</u>
Input the follwoing information:
  - DTM geometry: *table & column*
  - DTM identifier: *column & TIN ID (value)
  - The following command will be send:
    ```sql
    SELECT [Attribut name] FROM [Schema].[Table] WHERE [Attribute name (PK)] = [Attribute name (PK)]
    ```
  - *Enable* breaklines if you want to process: Table, Column (for geometry)
  and Column (for identity). The following command will be send:
    ```sql
    SELECT ST_AsEWKT([Table_BK].[Attribute name BK]) FROM [schema].[Table_BK] JOIN [schema].[Table_TIN] ON ([Table_BK].[Attribute name BK (PK)] = [Table_TIN].[Attribut name TIN]) WHERE [Table_TIN].[Attribute name TIN] = [Attribute value TIN (PK)]
    ```

- <u>Custom query</u>: you can input your custom query string here! 
And enable another string to query the breakline data! 

### <a name="geotiff"/> **GeoTiff**

TIFF file, specifically an georeferenced elevation grid consisting of pixels with a regular size.

## <a name="filter"/> **Filter settings**

Filter settings allow cropping the input data to a defined **extend** in **x** and **y**, relative to origin.
To set extend a user-defined origin has to be set (see [**Level of Georeferencing**](#logeoref)).
Also a single axis can be cropped, 0.0 disables extend for an axis.

Further a **zFilter** can be set. This defines a threshold for removing points with less impact to the resulting elevation-mesh than the given value.
Both setting can be used to reduce vertex/triangle count if errors occur on export.
 

## <a name="export"/> **Export settings**

Under export settings, the user can customize the IFC file that will be generated by the IFCTerrain tool.

Currently supported **export file formats**: 

- IFC (STEP Physical File (SPF) - ISO 10303-21)
- IFCXML (ISO 10303-28) 
- IFCZIP (embedded IFC file in zip - especially recommended for very large file conversion!)

You can select them by the drop-down menu when choosing the storage location!

![Export file formats](Resources/IFCTerrain/export_file_formats.PNG)

### <a name="version&shape"/>  IFC Version & Shape representation

![IfcVersionShape](Resources/IFCTerrain/IFCTerrain_version_shape.PNG)

- *Select* a **Ifc version** ([[more information|IFC-Schema]])
- *Select* a **shape representation** ([[more information|Terrain-Models]])

  *Keep in mind*: not every BIM authoring software is able to represent these different 
  models in the same way. Which model type should be exported depends on the software 
  that the generated Ifc file shall be imported in.
  (For more information use the blink above!)

- *Swtich* if you want to store the dtm via entity 
*IfcGeographicalElement* (only above IFC2x3 supported) 


### <a name="logeoref"/> **Level of Georeferencing**
![LoGeoRef](Resources/IFCTerrain/LoGeoRef_GUI.PNG)

You can read all the the necessary information: [[here|Level-of-Georeferencing]]

- *Select* LoGeoRef level: 30/ 40/ 50
- *Do* your settings - as need!
  - *switch* to use a custom orgin and input via the fields
  - input your rotation (unit: degrees)
  - ...

### <a name="metadata"/> **Metadata**

There is also a support of metadata stored directly 
in the IFC file or in a separate file (JSON). 
This can be read: [[here|Metadata]]

You can do the following inputs:

* <u>Tab: "IFC project settings"</u>
  * stores directly in IFC file
  * metadata about project (name & organization)
* <u>Tab: "Metadata export"</u>
  * *check* the wanted norms and *open* input box to set metadata
  * *check* the storage options (at least one of them, if wanted)
  
    
### <a name="json"/> **JSON settings**

Each conversion writes a config file (as JSON file) that can be reused by [[IFCTerrainCommand|IFCTerrain-Command]].

The config file will be written in the same location as the ifc file. The naming scheme is as follows:

```
config_[file format]_[ifc version]_[ifc shape representation].json
```

*Keep in mind*: each convert (with the same settings of file, version and shape representation) will override the setting file.

## <a name="logging"/> **Logging**

A log file is written for each export. This is always located at the  storage location of the IFC file. If a conversion does not work as  intended, the necessary information is saved here. The naming scheme is as follows:

```
[filename]_[date (month + day)]_[export time (min)].log
```

You can **select** between different *verbosity level* those are:

| verbosity Level                 | Description                                                  | Recommend for                                                |
| ------------------------------- | ------------------------------------------------------------ | ------------------------------------------------------------ |
| Warning<br /> (default setting) | reports only errors *or* warning<br /> (which may cause an error) | user (which only want to convert an file)                    |
| Information                     | add reports about information & results                      | user (which need some more information)                      |
| Debug                           | add reports about the most important work steps              | developer (default)                                          |
| Verbose<br /> (SPAM ALLERT)     | add reports about *all* working steps                        | developer (if needed); <br />**Warning**: it may will produce large files! |

**GUI logging**

The most important information will be shown in the gui. (Verbosity level are *not* supported here!)
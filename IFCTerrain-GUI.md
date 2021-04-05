The IFCTerrainGUI application is for inexperienced users who have not worked with the converter before. In the following the **essential functions** are **listed** and **explained**.

**<u>Table of contents</u>**

- [**Workflow**](#workflow)
- [**Import settings**](#import)
  - [**LandXML** and **CityGML**](#xml)
  - [**DXF** - Drawing Interchange File format](#dxf)
  - [**REB** data (formats DA45, DA49 _or_ DA58)](#reb)
  - [Elevation Grid (**xyz**|**txt**)](#grid)
  - [Grafbat (GEOgraf)](#grafbat)
  - [PostGIS](#postgis)
- [**Export settings**](#export)
  - [IFC Schema Version](#schema)
  - [Shape representation](#shape)
  - [Level of Georeferencing](#logeoref)
  - [Metadata](#metadata)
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

  (3) **'Process'** the settings! *Check* the made settings in the *information panel*

- Export Settings:

  (4) <u>IFC Schema / IFC Version</u> 

  - **Choose** your target scheme! (may the supporting functions are different)
  - If desired, select the export fields for exporting *IfcXML* or *IfcGeographicalElelment*. 

  (5) <u>IFC Shape Representation</u>

  - **Select** the *available* shape representation! 
  - ~~Input a minimum distance if needed.~~ ( --> currently unavailable)

  (6) <u>Level of Georeferencing</u> (currently in draft)

  - **Choose** the Level of Georeferencing. 
  - Select the required settings (eg. default). 
  - **'Apply'** your Selection! 

  (7) <u>METADATA</u> 

  - Make the settings that you would like to use. 
  - Finally, you should confirm the settings made by clicking **'Apply'**!
  
- **Logging**

  - Read the information in logging panel
  - Change verbosity level (if needed - mainly for developer important)

- **Target file location**

  (8) **Select** the storage location! 

  (9) **Select** via the drop - down menu the target - file format (*.ifc; *.ifcxml; *.ifczip)

- **Start**

  (10) **Start** conversion process. The "current" settings are used!



## <a name="import"/> **Import settings**

In the tool you can **navigate via the different tabs** which data format you want to read. The following data types can be read, as long as they **contain terrain information**:

### <a name="xml"/> **LandXML** and **CityGML**

XML-files, mainly used in GIS context.

![TIN import](Resources/IFCTerrain/IFCTerrain_XML.PNG)

- **Choose** between *LandXML* and *CityGML* after "Read 'LandXML/ CityGML file'".

- if "LandXML" was selected, it is then possible to select whether break lines are to be processed. These must be contained in the <Breaklines> tag. 

- for CityGML the processing of break lines is *currently not possible*.



### <a name="dwg"/> **D**rawing **I**nterchange **F**ile format (**DXF**) 

Vector format, mainly used in CAD context. 

![DXF import](Resources/IFCTerrain/IFCTerrain_DXF.PNG)

- **Condition**: the layers must contain *points and lines* or *faces (mesh)*. **Otherwise**: no conversion can be performed!
- **Open** the file and wait until all layers are listed up
- **Select** the layer in which the terrain information is stored 
- **Choose** between: *points/ lines* OR *faces* 
- if **broken lines** are to be processed, this must be selected with "Yes". Then **select** the *layer* in which the *break lines* are stored.
- The settings are to be accepted via the "Process" button.



### <a name="reb"/> **REB data** (formats DA45, DA49 or DA58)

"Datenarten" - format, raster - format which contains layers

![REB import](Resources/IFCTerrain/IFCTerrain_REB.PNG)

- **Open** the file
- **Select** the horizon in which the terrain data is stored 
- **Process** to save the selected horizon



### <a name="grid"/> **Elevation Grid**

**Grid**, specifically an elevation grid consisting of points and a regular size of the grid "tiles" (simple .xyz data format)

![Grid import](Resources/IFCTerrain/IFCTerrain_GRID.PNG)

- **Open** the grid file (you may have to distinguish between: *.xyz and *.txt when opening)
- *Input* (default = 1 m) grid size
- Furthermore, a **bounding box** can be set by ticking the field, entering the corresponding values (unit: metre)



### <a name="grafbat"/> **Grafbat (GEOgraf)**

Project exchange format (*.out). Mainly used in GEOgraf A³ for project exchange. (Version independent!)
The official documentation can be found [here](https://vps2.hhk.de/geograf/Hilfe/GEOgraf/Anhang/Formatdokumentation/GRAFBAT_Format/GRAFBAT_Format.htm). (Only formatting according to this documentation is supported!)

![OUT import](Resources/IFCTerrain/IFCTerrain_Grafbat.PNG)

- **Open** the *.out - file!

- **Choose** how the file will be processed:

  - *triangles* - The meshing is read! 
  - ~~*points/lines*~~ - Only use of points and lines (mesh will be ignored) (currently unavailable)
  - ~~*points*~~ - "artificial" calculation about the contained points (currently unavailable)

- **Decide** which point species are to be processed. If these are left blank, all types will be read.

- **Decide** whether a status (position and height) should be ignored! (Otherwise may the TIN is incomplete!)

- Processing of **break edges** are available! Here a line type containing the break lines is still to be specified

- *Outlook:* automate processing of break edges. (Required: IFC 4.3 support)

  

### <a name="postgis"/> **PostGIS**

Database - connection to an object-relational database and the PostGIS essay. (Other database types are not supported!)

![PostGIS Import](Resources/IFCTerrain/IFCTerrain_PostGIS.PNG)

- **Input** user information & database information to connect and query a DTM
- An account is required that can send a SELECT command for an existing PostGIS database. 
  <u>Note</u>: no data such as passwords are stored! These are only required for establishing a database connection.

- It requires (without break edges): 

  - a database, a scheme, 

  - the table & column containing the TIN,

  - the column with the TIN ID (which is in the same table as the TIN) 

  - The following SELECT command is sent to the database:

    ```sql
    SELECT [Attribut name] FROM [Schema].[Table] WHERE [Attribute name (PK)] = [Attribute name (PK)]
    ```

    

- If break lines are to be processed, it is still necessary:

  - a table & column containing the break lines

  - For the connection between break line and TIN, a column is to be kept that contains the corresponding TIN ID

  - The following SELECT command is sent to the database: 

    ```sql
    SELECT ST_AsEWKT([Table_BK].[Attribute name BK]) FROM [schema].[Table_BK] JOIN [schema].[Table_TIN] ON ([Table_BK].[Attribute name BK (PK)] = [Table_TIN].[Attribut name TIN]) WHERE [Table_TIN].[Attribute name TIN] = [Attribute value TIN (PK)]
    ```

    

## <a name="export"/> **Export settings**

Under export settings, the user can customize the IFC file that will be generated by the IFCTerrain tool.

Currently supported **export file formats**: 

- IFC (STEP Physical File (SPF) - ISO 10303-21)
- IFCXML (ISO 10303-28) 
- IFCZIP (embedded IFC file in zip - especially recommended for very large file conversion!)

You can select them by the drop-down menu when choosing the location!

![PICTURE export file formats](Resources/IFCTerrain/export_file_formats.PNG)



### <a name="schema"/>  **IFC Schema Version**

You can read all the necessary information [here](IFCTerrain/IFC-Schema).

![IfcVersion](Resources/IFCTerrain/IFCTerrain_version.PNG)

- **Select** a version
- *Check* if you want to export via entity *IfcGeographicalElement* (only above IFC2x3)



### <a name="shape"/> **Shape representation**

You can read all the necessary information [[here|Terrain-Models]].

![IfcShape](Resources/IFCTerrain/IFCTerrain_shape.PNG)

- **Select** a shape (select a version first)

  *Keep in mind*: not every BIM authoring software is able to represent these different models in the same way. Which model type should be exported depends on the software that the generated Ifc file shall be imported in.
  (For more information use the blink above!)

- ~~Input minimum distance (unit: metre)~~. (currently unavailable, work in progress!)

  Description: define a minimum distance between points that is allowed in the final mesh of the terrain model. For beginner users this input should be left at its standard value of 1 meter.




### <a name="logeoref"/> **Level of Georeferencing**

You can read all the the necessary information [[here|Level-of-Georeferencing]].

![LoGeoRef](Resources/IFCTerrain/IFCTerrain_LoGeoRef.PNG)

- **Select** LoGeoRef (30, 40 or 50)
- *Do* your settings - as need!
- **Apply** the settings.



### <a name="metadata"/> **Metadata**

There is also a support of metadata stored directly in the IFC file or in a separate file (JSON). This can be read [[here|Metadata]].

You can do the following inputs:

* Tab: "IFC project settings"
  * stores directly in IFC file
  * metadata about project (name & organization)
  * if you leave blank: default values (placeholder) will be set
* Tab: "IFC property set" - stores directly in IFC file (DRAFT currently unavailable)
* Tab: "JSON export" 
  * stores in separate JSON - file
  
  * *check* the wanted norms and *open* input box
  
  * *apply* the settings (otherwise they will not be done)
  
    

### <a name="json"/> **JSON settings**

Each conversion writes a config file (as JSON file) that can be reused by [[IFCTerrainCommand|IFCTerrain-Command]].

The config file will be written in the same location as the ifc file. The naming scheme is as follows:

```
config_[file format]_[ifc version]_[ifc shape representation].json
```

Keep in mind: each convert (with the same settings of file, version and shape representation) will override the setting file.



## <a name="logging"/> **Logging**

A log file is written for each export. This is always located at the  storage location of the IFC file. If a conversion does not work as  intended, the necessary information is saved here. The naming scheme is as follows:

```
[filename]_[date (month + day)]_[export time (min + sec)].log
```

You can **select** between different *verbosity level* those are:

| verbosity Level                 | Description                                                  | Recommend for                                                |
| ------------------------------- | ------------------------------------------------------------ | ------------------------------------------------------------ |
| Warning<br /> (default setting) | reports only errors *or* warning<br /> (which may cause an error) | user (which only want to convert an file)                    |
| Information                     | add reports about information & results                      | user (which need some more information)                      |
| Debug                           | add reports about the most important work steps              | developer (default)                                          |
| Verbose<br /> (SPAM ALLERT)     | add reports about *all* working steps                        | developer (if needed); <br />**Warning**: it may will produce large files! |

**GUI logging**

The most important information will be shown in the gui. (Verbosity level are **not** supported here!)
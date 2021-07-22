As an **alternative** to the graphical user interface, it is possible to use the IFCTerrainCommand.exe for generating terrain models in IFC format.  For that, **a *.json file is required**, that contains the information that  is required to run the application. You can use this for *batch processing*!

-----

**<u>Table of contents</u>**

- [**JSON**-settings](#json)
  - [Attributes (file unspecific)](#attributes)
  - [Attributes (Georeferencing)](#attributes-LoGeoRef)
  - [Attributes (file specific)](#attributes-generic)
    - [DXF - Drawing Interchange File Format](#dxf)
    - [REB (DA45, DA49, DA58)](#reb)
    - [GRAFBAT (GEOgraf A³)](#grafbat)
    - [PostGIS](#postgis)
    - [Elevation Grid](#grid)
  
- [Testing software for developer [NOT up to date]](#testing)

------------
## <a name="json"/>JSON-Settings

The json attributes to convert a dtm are listed below. These are divided into: **file unspecific** and **file specific attributes**.

Keep in mind!: Upper and lower case must be observed!

### <a name="attributes"/> Attributes (file unspecific)

| attribute           | value range                                                  | description                                                  |
| ------------------- | ------------------------------------------------------------ | ------------------------------------------------------------ |
| filePath            | valid file path [string]                                     | Path of the input file                                       |
| fileName            | valid file path string                                       | Filename of the input file (without file extension)          |
| fileType            | DXF (0), LandXML (1), CityGML (2), Grafbat (3), PostGIS (4), Grid (5), REB (6) [string OR integer] | File format of the input file                                |
| is3D                | true; false                                                  | Describes whether the generated terrain model should be 3-dimensional or not |
| ~~minDist~~         | ~~double~~                                                   | Sets the minimum distance between nodes in the terrain model [Currently not supported!] |
| destFileName        | valid file path [string]                                     | Path and filename of the output file                         |
| projectName         | string                                                       | The project name in the output IFC file                      |
| editorsFamilyName   | string                                                       | The editors family name in the output IFC file               |
| editorsGivenName    | string                                                       | The editors given name in the output IFC file                |
| editorsOrganisation | string                                                       | The editors organization name in the output IFC file         |
| outIFCType          | IFC2x3 (0); IFC4 (1); [string OR integer]                    | Sets the IFC version of the output file                      |
| outFileType         | Step (0); ifcXML (1), ifcZip (2); <br />[string OR integer]  | Sets the file format of the output file. Step --> *.ifc; ifcXML --> *.ifcxml, ifcZip ---> *.zip (contains the *.ifc file) |
| surfaceType         | GCS (0); SBSM (1); TFS (2) <br />[string OR integer]         | Sets the terrain model type for the output IFC file: GCS=GeometricCurveSet; SBSM=ShellBasesSurfaceModel; TFS=TriangulatedFaceSet |
| geoElement          | true; false                                                  | Setting, that decides whether the output IFC file should contain an IfcGeographicElement of the terrain or not |
| gridSize            | integer                                                      | The distance between points in the *grid input file*         |
| **Logging**         | -                                                            | Below the required parameters to write a log file!           |
| logFilePath         | string                                                       | Storage destination for the log file. Hint: The means only the path.<br />Hint: The file name is assigned by IfcTerrain! |
| verbosityLevel      | verbose (0), debug (1), info (2), warning (3), error (4) [string OR integer] | Setting of user defined verbosity Level.                     |

### <a name="attributes-LoGeoRef"/>Attributes (Georeferencing)

| attribute      | value range        | description                                                  |
| -------------- | ------------------ | ------------------------------------------------------------ |
| logeoref       | 30/40/50 [integer] | Decides which level to use. Depending on this, different parameters are to be assigned! The number stands for a level. For more background information: [*Georeferencing*](Level-of-Georeferencing) |
| customOrigin   | true; false        | Describes whether the project coordinate origin should  be set to the user defined position or not. If this is not the case, the following three lines are not necessary! |
| xOrigin        | double             | The x component of the *custom origin*. This value will be ignored, if you set "customOrigin" to false! |
| yOrigin        | double             | The y component of the *custom origin*. This value will be ignored, if you set "customOrigin" to false! |
| zOrigin        | double             | The z component of the *custom origin*. This value will be ignored, if you set "customOrigin" to false! |
| trueNorth      | double             | Rotation against true north.                                 |
| **Level 50**   | -                  | Below the required or possible attributes for Level 50       |
| scale          | double             | Scale number of a projected coordinate reference system      |
| crsName        | string             | Name of the CRS (EPSG-Code)                                  |
| crsDescription | string             | Description to the CRS.                                      |
| geodeticDatum  | string             | Name of the geodetic datum                                   |
| verticalDatum  | string             | Name of the vertical datum                                   |
| projectionName | string             | Name of the projection name                                  |
| projectionZone | string             | Name of the projection zone                                  |



### <a name="attributes-generic"/> Attributes (file specific)

The attributes of the respective file format are to be added. (All other attributes can be omitted)

#### <a name="dxf"/> Drawing Interchange File Format (DXF)

| attribute | vale range  | description                                                  |
| --------- | ----------- | ------------------------------------------------------------ |
| layer     | string      | Name of the layer that contains terrain information in an input DXF file |
| isTin     | true; false | Describes whether an input DXF file contains tin information (faces) or not |



#### <a name="reb"/> REB (DA45, DA49, DA58)

| attribute | vale range      | description                                             |
| --------- | --------------- | ------------------------------------------------------- |
| horizon   | integer         | Number of the horizon that contains terrain information |
| isTin     | true; ~~false~~ | Always use ("true")                                     |



#### <a name="grafbat"/> GRAFBAT (GEOgraf A³)

| attribute       | vale range  | description                                                  |
| --------------- | ----------- | ------------------------------------------------------------ |
| isTin           | true; false | Decides whether the processing should be done via Points & Lines (=false) or Faces (=true). |
| onlyTypes       | true; false | Decides whether all types (=false) or only selected ones (=true) are to be used. If filtering is to be used, the entry must be made via  "layer". |
| layer           | string      | Designation of the types. Separation via: "/" ";" "," permissible |
| onlyHorizon     | true; false | Decides whether all horizons (=false) or only selected ones (=true)  are to be used. If filtering is to be used, the entry must be made via  "horizonFilter". |
| horizonFilter   | string      | Input only if "onlyHorizon" is true. Designation of specific horizons. Separation via: "/" ";" "," permissible |
| ignPos          | true; false | Decides whether the status code for the location position should be ignored (=true). |
| ignHeight       | true; false | Decides whether the status code for the height position should be ignored (=true). |
| breakline       | true; false | Decides whether break edges are to be processed (true). If this is not the case, the following line is not necessary! |
| breakline_layer | string      | Name of the layer that contains the breakline. (only one layer is allowed) |



#### <a name="postgis"/> OGC - PostGIS

| attribute        | value range     | description                                                  |
| ---------------- | --------------- | ------------------------------------------------------------ |
| isTin            | true; ~~false~~ | Always use "true"                                            |
| host             | string          | Link to the host database                                    |
| port             | integer         | Specifying the port for the database connection              |
| user             | string          | Specification of the user name for authentication with the database |
| password         | string          | Specification of the password for authentication with the database |
| database         | string          | Target database                                              |
| schema           | string          | Target schema                                                |
| tin_table        | string          | Specify the table that contains the TIN                      |
| tin_column       | string          | Specify the column that contains the *geometry* of the TIN   |
| tinid_column     | sting           | Specify the column that contains the *ID* of the TIN         |
| tin_id           | integer         | Specification of a TIN ID to be read out                     |
| breakline        | true; false     | Decides whether break edges are to be processed (true).  If this is not the case, the following lines are not necessary! |
| breakline_table  | string          | Specify the table that contains the geometry of the break lines |
| breakline_column | string          | Specify the column that contains the geometry of the break lines |
| breakline_tin_id | string          | Specify the column that contains the TIN ID  !Not to be confused with "tin_id". |

#### <a name="grid"/> Elevation Grid

| attribute                        | value range     | description                                                  |
| -------------------------------- | --------------- | ------------------------------------------------------------ |
| isTin                            | ~~true~~; false | Always use "false"                                           |
| bBox                             | true / false    | Decides on the use of the BoundingBox. If the BoundingBox is to be used (true), the following fields must be provided with values. |
| bbNorth, bbEast, bbSouth, bbWest | double          | Values of BoundingBox.                                       |

## <a name="testing"/> ~~Testing software for developer~~ [not up to date]

The windows-batch program is a executive testing software. It reads from the ``IFCTerrainTestData``the config data (``IFCTerrainTestData/ 99_JSON``) and is exporting the results of the test data to the export folder (``IFCTerrainTestData/ 00_Export``). This folder will be opened automatically. It creates test IFC-data for:

- [ ] TIN (LandXML, CityGML)
- [ ] CAD (DXF)
- [ ] GRID (XYZ)
- [ ] REB (DA45, DA49, DA58)
- [ ] GEOgraf (OUT)
- [ ] ~~Database (PostGIS)~~ (currently not available) 
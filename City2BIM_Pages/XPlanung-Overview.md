<img src="Resources/City2BIM/XPlanung/overview.png" alt="Xplanung_Overview" align="center" width="800"/>

### General

**Continuation and extension of the City2RVT plugin** as part of the research project "LandBIM" (01.08.2019 to 31.07.2021, HTW Dresden, Faculty of Geoinformation). The following functions have been added:

- **Import XPlanung-file:** Import of XPlanung data (data of urban land use planning)

- **Exports XPlanung to IFC:** Own IFC exporter with the possibility to filter data to be exported
- **Modify/Hide Layer in view: **Tool for showing and hiding imported layers by theme complexes
- **Properties/Properties to edit: ** Display, editing and storage of factual data as a clearer alternative to "shared parameters"
- Management of property data in Revit "data storages"

---

### Import XPlanung data

Via ![XPlanung_Logo](Resources/City2BIM/Icons/xplanung_logo.png)the  , data from XPlanung, i.e. urban land use planning data, can be imported into the BIM authoring software Autodesk Revit. 

#### Requirements

The following requirements must be met or present:

- XPlanung file in *.gml format
- Autodesk Revit project, where the project base point must be in the project area of the XPlanung file (roughly enough)<br>*Hint*: You can use our georeferencing tool for that ([tool guide](City2BIM-Georeferencing)).



#### User Interface

After calling the button "XPlanung" the following GUI opens: 

![GUI_general](Resources/City2BIM/XPlanung/xplanung_gui_general.png)

Please proceed as follows:

1. **Browse**: open the XPlanung-GML file
2. **Layer Selection**: Select the layers you want to import. (Hint: at least one layer) <br> Please note that you can use the buttons "*Select All*" <u>or</u> "*Clear All*" for faster selection.
3. [Optional] **Drape on Terrain**: (Note: *Only available if a terrain is already imported!*) Via this function the XPlanung data will be draped on the Terrain.<br>If there is no terrain, the layers are not draped and will be placed on (Revit) <u>acutal defined</u> zero height.
4. [Optional] **Spatial Filter**: If you want to use only a selected range. For this you only have to check the selection box (*Use Spatial Filter*). Then you can choose between "*Circle*" or "*Square*". Now input the desired value.
5. **Import**: Finish the import.

#### Example

*Selection of the required data:*

![Gui_Import_Example](Resources/City2BIM/XPlanung/gui_import_example.png)

*Result in Revit (3D view):*

![Gui_Import_Example](Resources/City2BIM/XPlanung/import_result_with_dtm.png)

#### Manage Properties

All imported areas / lines have property data at their disposal.<br>Via the Icon:![Icon_Manage_Properties](Resources/City2BIM/Icons/manage_props.png) you can request the (XPlanung / GML) properties of the **selected** object.

*Example request:*

![Example_Request_Properties](Resources/City2BIM/XPlanung/import_example_properties.png)

<u>Please note:</u>

- you can see the properties of the selected object
- *manipulate* already existing properties
- *add & remove* properties


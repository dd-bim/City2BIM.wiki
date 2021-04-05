The *developer documentation* provides important information from the developer's point of view.

----

Table of Contents

------

## General structure

For the basic structure, the following figure is intended:

![Overview - IFCTerrain](Resources/IFCTerrain/IFCTerrain_Process_ENG.png)

The program flow can be described by nine essential steps.

### Step (1) - Program usage

First of all, a distinction is made in the usage. Here, a decision is made between **IFCTerrain GUI** and **IFCTerrain Command**.
To use the **GUI**, the user must provide input. This can be read here:

[[here|IFCTerrain-GUI]]

To use the **Command**, the user must provide input data (JSON file). This can be read here:

[[here|IFCTerrain-Command]]

### Step (2) - JSON settings

The file:

```c#
BIMGISInteropLibs/IFCTerrain/JsonSettings.cs
```

is essential for the **control of the entire program flow**. Three classes are implemented:

- JsonSettings - All essential settings for configuration are made here. 

  ---

  To store for the export of the metadata:

- JsonSettings_DIN_SPEC_91391_2

- JsonSettings_DIN_18740_6

  ---

T





### Step (3)
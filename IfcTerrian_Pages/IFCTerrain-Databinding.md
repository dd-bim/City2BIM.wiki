Databinding is a frequently used technology in connection with 
WPF applications. 

The following lecture (german) might be helpful for familiarization:
- Visual C# - Grundlagen - Profiwissen - Rezepte (Autor: Jürgen, Kotz; 2019)
- WPF 4.5 und XAML - Grafische Benutzeroberflächen für Windows (Autor: Jörg Wegener)
(Kapitel 7 und 8)

The following is a brief summary, which can also be found in the above-mentioned 
lecture. 

- The **goal** of the data binding with IfcTerrain / DTM2BIM is to configure the ``Config.cs`` direct 
to configure. This has the advantage that already existing enumerations 
(e.g.: ``BIMGISINteropLibs/IFC/WriteInput.cs`` --> ``SurfaceType``) can be used.
In addition, it has the advantage that the configuration is "more stable" and does not have to be
prepared with "many" functions & queries in the code-behind. 

- What is **databinding** in the **context of IfcTerrain**? ([!]add example from MainWindow.xaml[!])

- **Getting started**: so that a class can be used for data binding 
it must first be prepared.
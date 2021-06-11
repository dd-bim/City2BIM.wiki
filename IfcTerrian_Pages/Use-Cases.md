This document provides description and explains the functionality of the IFCTerrain software tool. The main purpose of IFCTerrain is transforming terrain models of different data formats into IFC (Industry Foundation Classes), which is the common open data exchange format in BIM (Building Information Modeling).

## Usability of generated IFC files in other software

Keep in mind that IFCTerrain generates IFC files according to the specified standards of buildingSMART. Unfortunately not every software that works with IFC files is able to interpret these files completely. The following table contains information on how some available software can interpret IFCTerrain-generated IFC files.

<style type="text/css">
.tg  {border-collapse:collapse;border-spacing:0;}
.tg td{border-color:black;border-style:solid;border-width:1px;font-family:Arial, sans-serif;font-size:14px;
  overflow:hidden;padding:10px 5px;word-break:normal;}
.tg th{border-color:black;border-style:solid;border-width:1px;font-family:Arial, sans-serif;font-size:14px;
  font-weight:normal;overflow:hidden;padding:10px 5px;word-break:normal;}
.tg .tg-9wq8{border-color:inherit;text-align:center;vertical-align:middle}
.tg .tg-5lue{background-color:#FBE4D5;text-align:center;vertical-align:middle}
.tg .tg-wa1i{font-weight:bold;text-align:center;vertical-align:middle}
.tg .tg-637n{background-color:#E2EFD9;text-align:center;vertical-align:top}
.tg .tg-4v7k{background-color:#FCB2B2;border-color:inherit;text-align:center;vertical-align:top}
.tg .tg-uzvj{border-color:inherit;font-weight:bold;text-align:center;vertical-align:middle}
.tg .tg-ir8m{background-color:#E2EFD9;border-color:inherit;text-align:center;vertical-align:middle}
.tg .tg-321r{background-color:#FBE4D5;border-color:inherit;text-align:center;vertical-align:middle}
.tg .tg-6n5m{background-color:#E2EFD9;border-color:inherit;text-align:center;vertical-align:top}
.tg .tg-nrix{text-align:center;vertical-align:middle}
.tg .tg-tdtj{background-color:#FCB2B2;text-align:center;vertical-align:top}
.tg .tg-fmx5{background-color:#FCB2B2;text-align:center;vertical-align:middle}
.tg .tg-q6ie{background-color:#FBE4D5;text-align:center;vertical-align:top}
</style>
<table class="tg">
<thead>
  <tr>
    <th class="tg-uzvj" colspan="2" rowspan="2">Softwareprodukt</th>
    <th class="tg-uzvj" colspan="3">STEP Physical File (*.ifc)</th>
    <th class="tg-uzvj" colspan="3">IFCXML (*.ifcXML)</th>
  </tr>
  <tr>
    <td class="tg-9wq8">IfcGCS</td>
    <td class="tg-9wq8">IfcSBSM</td>
    <td class="tg-9wq8">IfcTFS</td>
    <td class="tg-9wq8">IfcGCS</td>
    <td class="tg-9wq8">IfcSBSM</td>
    <td class="tg-9wq8">IfcTFS</td>
  </tr>
</thead>
<tbody>
  <tr>
    <td class="tg-uzvj" rowspan="2"><b>FZK Viewer KIT</b></td>
    <td class="tg-9wq8">Import</td>
    <td class="tg-ir8m">✓</td>
    <td class="tg-ir8m">✓</td>
    <td class="tg-ir8m">✓</td>
    <td class="tg-ir8m">✓</td>
    <td class="tg-ir8m">✓</td>
    <td class="tg-ir8m">✓</td>
  </tr>
  <tr>
    <td class="tg-9wq8">Verarbeitung</td>
    <td class="tg-ir8m">✓</td>
    <td class="tg-ir8m">✓</td>
    <td class="tg-321r">🗶*</td>
    <td class="tg-321r">🗶*</td>
    <td class="tg-321r">🗶*</td>
    <td class="tg-321r">🗶*</td>
  </tr>
  <tr>
    <td class="tg-uzvj" rowspan="2"><b>DDS-CAD<br>Viewer</b></td>
    <td class="tg-9wq8">Import</td>
    <td class="tg-6n5m">✓</td>
    <td class="tg-6n5m">✓</td>
    <td class="tg-6n5m">✓</td>
    <td class="tg-4v7k">🗶</td>
    <td class="tg-4v7k">🗶</td>
    <td class="tg-4v7k">🗶</td>
  </tr>
  <tr>
    <td class="tg-9wq8">Verarbeitung</td>
    <td class="tg-6n5m">✓</td>
    <td class="tg-6n5m">✓</td>
    <td class="tg-6n5m">✓</td>
    <td class="tg-4v7k">🗶</td>
    <td class="tg-4v7k">🗶</td>
    <td class="tg-4v7k">🗶</td>
  </tr>
  <tr>
    <td class="tg-uzvj" rowspan="2"><b>Solibri</b></td>
    <td class="tg-9wq8">Import</td>
    <td class="tg-6n5m">✓</td>
    <td class="tg-6n5m">✓</td>
    <td class="tg-6n5m">✓</td>
    <td class="tg-4v7k">🗶</td>
    <td class="tg-4v7k">🗶</td>
    <td class="tg-4v7k">🗶</td>
  </tr>
  <tr>
    <td class="tg-nrix">Verarbeitung</td>
    <td class="tg-5lue">🗶*</td>
    <td class="tg-637n">✓</td>
    <td class="tg-637n">✓</td>
    <td class="tg-tdtj">🗶</td>
    <td class="tg-tdtj">🗶</td>
    <td class="tg-tdtj">🗶</td>
  </tr>
  <tr>
    <td class="tg-wa1i" rowspan="2"><b>Autodesk Revit</b></td>
    <td class="tg-nrix">Import</td>
    <td class="tg-637n">✓</td>
    <td class="tg-637n">✓</td>
    <td class="tg-637n">✓</td>
    <td class="tg-637n">✓</td>
    <td class="tg-637n">✓</td>
    <td class="tg-637n">✓</td>
  </tr>
  <tr>
    <td class="tg-nrix">Verarbeitung</td>
    <td class="tg-637n">✓*</td>
    <td class="tg-637n">✓</td>
    <td class="tg-5lue">🗶**</td>
    <td class="tg-5lue">🗶*</td>
    <td class="tg-5lue">🗶*</td>
    <td class="tg-5lue">🗶*</td>
  </tr>
  <tr>
    <td class="tg-wa1i" rowspan="2"><b>Trimble Connect</b></td>
    <td class="tg-nrix">Import</td>
    <td class="tg-tdtj">🗶</td>
    <td class="tg-637n">✓</td>
    <td class="tg-637n">✓</td>
    <td class="tg-637n">✓</td>
    <td class="tg-637n">✓</td>
    <td class="tg-637n">✓</td>
  </tr>
  <tr>
    <td class="tg-nrix">Verarbeitung</td>
    <td class="tg-tdtj">🗶</td>
    <td class="tg-637n">✓</td>
    <td class="tg-637n">✓</td>
    <td class="tg-5lue">🗶*</td>
    <td class="tg-5lue">🗶*</td>
    <td class="tg-5lue">🗶*</td>
  </tr>
  <tr>
    <td class="tg-wa1i" rowspan="2"><b>GEOgraf A³</b></td>
    <td class="tg-nrix">Import</td>
    <td class="tg-tdtj">🗶</td>
    <td class="tg-637n">✓</td>
    <td class="tg-637n">✓</td>
    <td class="tg-fmx5">🗶</td>
    <td class="tg-tdtj">🗶</td>
    <td class="tg-tdtj">🗶</td>
  </tr>
  <tr>
    <td class="tg-nrix">Verarbeitung</td>
    <td class="tg-tdtj">🗶</td>
    <td class="tg-637n">✓</td>
    <td class="tg-637n">✓</td>
    <td class="tg-tdtj">🗶</td>
    <td class="tg-tdtj">🗶</td>
    <td class="tg-tdtj">🗶</td>
  </tr>
  <tr>
    <td class="tg-wa1i" rowspan="2"><b>RDF Ltd.<br>IFC Viewer</b></td>
    <td class="tg-nrix">Import</td>
    <td class="tg-637n">✓</td>
    <td class="tg-637n">✓</td>
    <td class="tg-637n">✓</td>
    <td class="tg-637n">✓</td>
    <td class="tg-637n">✓</td>
    <td class="tg-637n">✓</td>
  </tr>
  <tr>
    <td class="tg-nrix">Verarbeitung</td>
    <td class="tg-637n">✓</td>
    <td class="tg-637n">✓</td>
    <td class="tg-637n">✓</td>
    <td class="tg-637n">✓</td>
    <td class="tg-637n">✓</td>
    <td class="tg-637n">✓</td>
  </tr>
  <tr>
    <td class="tg-wa1i" rowspan="2"><b>Xbim Explorer</b></td>
    <td class="tg-nrix">Import</td>
    <td class="tg-tdtj">🗶</td>
    <td class="tg-637n">✓</td>
    <td class="tg-637n">✓</td>
    <td class="tg-tdtj">🗶</td>
    <td class="tg-637n">✓</td>
    <td class="tg-637n">✓</td>
  </tr>
  <tr>
    <td class="tg-nrix">Verarbeitung</td>
    <td class="tg-tdtj">🗶</td>
    <td class="tg-637n">✓</td>
    <td class="tg-637n">✓</td>
    <td class="tg-tdtj">🗶</td>
    <td class="tg-637n">✓</td>
    <td class="tg-637n">✓</td>
  </tr>
  <tr>
    <td class="tg-wa1i" rowspan="2"><b>12d Model</b></td>
    <td class="tg-nrix">Import</td>
    <td class="tg-tdtj">🗶</td>
    <td class="tg-637n">✓</td>
    <td class="tg-637n">✓</td>
    <td class="tg-tdtj">🗶</td>
    <td class="tg-637n">✓</td>
    <td class="tg-637n">✓</td>
  </tr>
  <tr>
    <td class="tg-nrix">Verarbeitung</td>
    <td class="tg-tdtj">🗶</td>
    <td class="tg-q6ie">✓</td>
    <td class="tg-q6ie">✓</td>
    <td class="tg-tdtj">🗶</td>
    <td class="tg-q6ie">✓</td>
    <td class="tg-q6ie">✓</td>
  </tr>
</tbody>
</table>


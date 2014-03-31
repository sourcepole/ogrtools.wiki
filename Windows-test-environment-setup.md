* QGIS Portable (2.0.1?)
  - http://webgis.arpa.piemonte.it/pub/qgis_portable.zip
  - Entpacken in C:\QGIS
* GDAL/OGR Nightly build von http://gisinternals.com/sdk/
  - http://gisinternals.com/sdk/Download.aspx?file=release-1600-gdal-mapserver.zip
    - bin\*.dll nach C:\QGIS\bin kopieren
    - bin\gdal\apps\* nach C:\QGIS\bin kopieren
    - C:\QGIS\bin\gdalplugins umbennennen nach C:\QGIS\bin\gdalplugins.xxx oder durch bin\gdal\plugins\* ersetzen.
  - http://gisinternals.com/sdk/Download.aspx?file=release-1600-gdal-mapserver\GDAL-1.10.0.win32-py2.7.msi
    - Installieren mit Python Home C:\QGIS\apps\Python27
* Interlis Plugin installieren
  - Folgendes Repository in QGIS registrieren und Interlis-Plugin von dort installieren
  - http://build.sourcepole.ch/qgis/beta.xml
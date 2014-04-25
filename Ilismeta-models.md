Ilismeta are precompiled Interlis models.

The QGIS Interlis plugin calls a web service which searches used models in repositories and returns a IlisMeta model.

Ili2c is used to convert Interlis models manually to Ilismeta:

    java -jar ili2c.jar --ilidirs '%ILI_DIR;http://models.interlis.ch/;%JAR_DIR' -oIMD --out /dev/stdout model1.ili [model2.ili ...]

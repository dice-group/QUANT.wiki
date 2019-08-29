Installation of [v1.0](https://github.com/dice-group/QUANT/releases/tag/v1.0):

**Requirements**
 Java 8, Maven 3, MongoDB Server, MongoDB Compass and Translate Shell (https://github.com/soimort/translate-shell#installation)

**Datasets**
https://github.com/dice-group/QUANT/tree/master/Data/Datasets

**How to run**
1. Create a database, called QaldCuratorFiltered, in MongoDB Compass
2. Create the following tables:
* 16 tables where each is named as same as each dataset filename
* UserDatasetCorrection. It contains the completed curation result performed by users.
* UserDatasetCorrectionTemp. It contains any changes exist during a curation process conducted by a user.
* UserLog. It contains detail of the changes made by a user after completing a curation.
* UserLogTemp. It contains detail of the changes exist during a curation process conducted by a user.
* User. It contains a list of credentials
3. Insert each dataset data into a related table. This is done by utilizing "Import Data" menu in MongoDB Compass. 
4. Insert data into "User" table.  
5. Run the project.



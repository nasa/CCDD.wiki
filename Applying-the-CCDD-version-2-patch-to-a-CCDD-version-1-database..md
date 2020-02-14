The CCDD-2 branch represents version 2 of the CCDD tool. How is version 2 different from version 1? In version 2 you will no longer have command arguments within the 'Command' table type instances. Instead there will be a column in the 'Command' table type instances for each individual command that stores the path to a 'Structure: Cmd Arg x' table type instance. This instance will contain all of the information for each argument of the command. An example of the new 'Command' table type with its default columns is shown below along with an example of the new 'Structure: Cmd Arg x' table type.

Command table type
![image](https://user-images.githubusercontent.com/35711309/74547040-18f57800-4f11-11ea-9120-9982c26ceb83.png)

Structure: Cmd Arg Ref table type
![image](https://user-images.githubusercontent.com/35711309/74547316-8b665800-4f11-11ea-9b9e-248594278e42.png)

If you CCDDv1 database has extra columns in the 'Command' table type that you would like to preserve during the patch than you will need to move them to a location before the command argument columns. If they are before the command argument columns they will be added to the new 'Command' table type. If they are after the command argument columns they will be added to the new 'Structure: Cmd Arg x' table type. I have included examples of this behavior below.

If your Command table type looked like the following
![image](https://user-images.githubusercontent.com/35711309/74549514-64118a00-4f15-11ea-842f-010f6f295a47.png)

Than your new Command table type would look like 
![image](https://user-images.githubusercontent.com/35711309/74547040-18f57800-4f11-11ea-9120-9982c26ceb83.png)

And your Structure: Cmd Arg Ref table type would look like
![image](https://user-images.githubusercontent.com/35711309/74547316-8b665800-4f11-11ea-9b9e-248594278e42.png)

This was most likely not what was intended as each argument would not have a 'Cmd CUI', 'OSMF CUIs' and a 'MSID' so they should go in the 'Command' table type and not the 'Structure: Cmd Arg Ref' table type.

So if your Command table type instead looked like the following


When you attempt to open a CCDDv1 database in CCDDv2 you will be asked to apply a patch to the database. If you select no it will stop trying to open the database. If you select yes it will backup the database before making any changes so that if something goes wrong no data is lost. If you have columns within you command tables besides the default 'Command Name' 
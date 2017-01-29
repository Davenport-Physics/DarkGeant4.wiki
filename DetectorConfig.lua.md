# Tables

`DetectorConfig = { Detector_Name = "Some String",
                    Number_Of_Detector_Components = n}`

The table DetectorConfig must always be initialized otherwise DarkGeant4 will halt. Elements of DetectorConfig include Detector_Name and Number_Of_Detector_Components. Both of these variables must be defined as their appropriate type, being a string and an integer respectively, otherwise the program will halt. Further, Number_Of_Detector_Components must be greater than or equal to 1.

`World = { Material = "Some specified material in Materials.lua",
           Volume_Type = "Some known volume",
           ...
           vars
           ...
           Inside = "None",
           Position = {0, 0, 0}}`

World is a table that must always be defined. Not having a World table will result in DarkGeant4 halting. Elements of World vary in amount depending on the Volume_Type you selected. To see what variables must be defined with regards to your specified volume type see [here](https://github.com/Davenport-Physics/DarkGeant4/blob/master/config/DetectorConfig.lua).

Elements that must always exist are Material, where Material is of string type and is a known material specified in the Materials.lua file. Inside, which should automatically be set to "None" and Position which should remain {0, 0, 0}. Inside and Position are present because of the present design of DarkGeant4. Being a minor issue, this may not be fixed any time soon.

# DetectorComponent_x Under Construction
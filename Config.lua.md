# Tables

`ConfigTable = { Module_Name = "Some String", PhysicsList = "Some String" }`

Module_Name is a string type, that must be initialized to a string.

PhysicsList is a string type, which must be an acceptable physics list. Acceptable physics lists are as follows

1. "Default"
2. "QGSP"
3. "QGSP_BERT"
4. "QGSP_BERT_EMV"
5. "QGSP_BERT_HP"
6. "QGSP_BERT_TRV"
7. "QGSP_BIC"
8. "QGSP_BIC_HP"
9. "QGSP_INCLXX"
10. "FTFP_BERT"

For more information on the physics list, see the [Geant4 Documentation](http://geant4.cern.ch/support/proc_mod_catalog/physics_lists/referencePL.shtml)

`DarkGeantOutputFile = { Name = "Some String", Location = "Some String"}`

Name is a string type that defines the file you want to outputted. If you do not provide a file, DarkGeant4 will halt.

Location is a string type that defines the directory you wish the data to be outputted to. By default it is nil, and data will be outputted to the module directory.
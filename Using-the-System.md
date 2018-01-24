# Project repository organization

Main repositories of the project are:
* Resources
* Objects
* Scripts
* Extra

"Resources" repository contains prefabs. The users have to use these prefabs in order to build his/her intelligent/environment. A prefab is an entity "ready to use". It contains the 3D model of an element and scripts related to its function.

"Objects" repository contains 3D models. The user can also use these entities to build systems. However, he may have to add script to these models to define a behavior.

"Scripts" repository contains all scripts. The scripts define behavior of all entities of the system. The users can drag and drop a script on an entity to add a behavior to the entity.

"Extra" repository contains elements related to the database server.

# Run the simulation

Once, the system is ready for simulation, the user has to start the database server. He has to launch the python script "database.py". The python command is "python database.py". The script will be generated in the repository a database named "database". This database will contain the dataset. Then, the user can press the start button in Unity.
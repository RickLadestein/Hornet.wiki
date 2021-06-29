# How to use the Hornet Framework
The hornet framework is specifically designed for easy Tangible Interface creation. 
In order to achieve this the design pattern Entity Component System is used. 
Many developers may know this design pattern from Unity where this pattern is the basis of game development.

## Entity Component System
The entity component system is a type of decorator pattern. The pattern has a container type that is called an Entity and can hold components and scripts that are important to the entity. The entity can firstly be "decorated" with components making the entity hold certain kinds of data like attributes or vectors. The entity can also be "decorated" with scripts. These scripts provide functionality to the entity and can give the entity certain behaviour depending on programmed functionality.

## Components
Components are objects that can be assigned to any entity within the scene. The main purpose of components is to contain specific data that is important for the entity to keep track of (e.g Mesh data, Materials). The entity keeps track of every component that it contains and some components like the MeshRenderComponent can use the data from MaterialComponent and MeshComponent to draw to the screen. 

## Scripts
Scripts are objects that can be assigned to any entity within the scene. The main purpose of scripts is to replace 
the messy game loop code with exchangable and assignable scripts that can bring functionality to every entity within the scene.
The Hornet Framework provides a base class for any script called "MonoScript" just like unity.
The every entity's scripts are executed at the end of every frame.

The MonoScript has 3 Different functions that can be called and each of them are specifically called by the framework for different reasons.
When the developer wants to execute his own functionality he has to override these functions within his own script class. 
The monoscript overrideable functions are:

1. Start: This function is called at the end of the first frame that updates this script. Usefull for resource and attribute initialisation
2. Update: This function is called once every frame. Usefull for things that need to happen each frame such as input handling
3. FixedUpdate: This function is called on a set update timer. Usefull for physics calculations





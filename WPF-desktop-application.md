# WPF desktop application

## Main window

<img src="img/MainWindow.png" alt="alt text" style="display:block;margin:auto;width:70%;"></img>

| Window element | Description |
|--|--|
| 1 | Configuration ribbon: for API, CALPHAD software and woking directories |
| 2 | Project ribbon: Create and/or select a project   |
| 3 | Script ribbon: Create, open, save and execute scripts |
| 4 | Information ribbon: The information panel is a user interface element within the application that provides additional information about selected classes or objects. When a user selects a class or object within the application, the information panel displays a detailed description of its properties, methods, and attributes. |
| 5 | The tree view is a hierarchical representation of the selected project, which displays the various elements of the project in a tree-like structure. The tree view allows users to navigate through the different levels of the project, accessing and modifying various components as needed. |
| 6 | The main working area is the central space where the primary views of the application are displayed. This is where the main views are loaded, providing users with the primary interface for interacting with the application. |

## Initial setup

Since the framework depends on external CALPHAD software to function, it is necessary to follow these steps to ensure a successful setup. These steps can be found under the "Window Element 1" menu, which is accessible from the main application menu. By following these steps, users can specify the location of the external software, set the working directory for the application, and configure which translation unit it should use. Once the setup is complete, users can begin using the framework to perform thermodynamic calculations and other related tasks. Therefore, it is important to follow these steps carefully and ensure that the setup is completed successfully in order to use the framework effectively.

|Step|Action|Description|
|--|--|--|
| 1 | Select the communication API | The .dll file is a library file that contains a set of methods or functions required for communication between the framework and the external CALPHAD software. These methods are essential for facilitating the exchange of information between the two systems, allowing the framework to access and utilize the features of the external software. By utilizing the methods provided in the .dll file, the framework can perform calculations and simulations that require the use of the external software. Therefore, the .dll file plays a crucial role in enabling seamless communication between the framework and the external CALPHAD software. |
| 2 | Select the path where the external software is installed | To set up the framework, you will need to provide the path to the external CALPHAD software installed on your system. This is necessary to enable the framework to locate and utilize the software for performing the required calculations. The path selection process involves choosing the directory where the software is installed on your system. Once you have selected the correct path, the framework will be able to access the CALPHAD software and execute the necessary calculations. |
| 3 | Select a working directory | The working directory is the primary directory where the databases and local scripts required by the framework will be stored. It is the default location where the framework searches for these files when executing calculations. If you choose to change the working directory, the framework will either create a new environment or load an existing one, depending on whether the new directory has previously been used as a working directory or not. Changing the working directory can be useful if you need to keep separate databases and scripts for different projects, or if you want to store your files in a different location. However, it is important to note that changing the working directory will affect the behavior of the framework, and it may not be able to locate the necessary files if they are not present in the new directory. Therefore, it is essential to ensure that all required files are copied or moved to the new directory before executing any calculations. |
# WPF desktop application
The WPF desktop application serves as the user interface for interacting with the 
framework on Windows operating systems. It provides a graphical user interface (GUI) 
that offers all the visual components, while the core implementation handles the 
communication and scripts necessary to interact with the external CALPHAD software. 
This separation of concerns helps to ensure that the framework can be used easily and 
effectively, without requiring users to have extensive technical knowledge or expertise.
By providing a clear and intuitive interface, the WPF desktop application allows users 
to focus on their materials and systems, rather than struggling with technical details.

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

Since the framework depends on external CALPHAD software to function, it is necessary to follow these steps to ensure a successful setup. 
These steps can be found under the "Window Element 1" menu, which is accessible from the main application menu. 

|Step|Action|Description|
|--|--|--|
| 1 | Select the communication API | The .dll file is a library file that contains a set of methods or functions required for communication between the framework and the external CALPHAD software. These methods are essential for facilitating the exchange of information between the two systems, allowing the framework to access and utilize the features of the external software. By utilizing the methods provided in the .dll file, the framework can perform calculations and simulations that require the use of the external software. Therefore, the .dll file plays a crucial role in enabling seamless communication between the framework and the external CALPHAD software. |
| 2 | Select the path where the external software is installed | To set up the framework, you will need to provide the path to the external CALPHAD software installed on your system. This is necessary to enable the framework to locate and utilize the software for performing the required calculations. The path selection process involves choosing the directory where the software is installed on your system. Once you have selected the correct path, the framework will be able to access the CALPHAD software and execute the necessary calculations. |
| 3 | Select a working directory | The working directory is the primary directory where the databases and local scripts required by the framework will be stored. It is the default location where the framework searches for these files when executing calculations. If you choose to change the working directory, the framework will either create a new environment or load an existing one, depending on whether the new directory has previously been used as a working directory or not. Changing the working directory can be useful if you need to keep separate databases and scripts for different projects, or if you want to store your files in a different location. However, it is important to note that changing the working directory will affect the behavior of the framework, and it may not be able to locate the necessary files if they are not present in the new directory. Therefore, it is essential to ensure that all required files are copied or moved to the new directory before executing any calculations. |

Once the setup process has been completed, you can verify that everything is working properly 
by checking the icons on each option within Window Element 1. When everything is functioning 
as expected, these icons should turn green, indicating that the software is ready to be used. 

<img src="img/ValidConfiguration.png" alt="alt text" style="display:block;margin:auto;width:70%;"></img>

## Creating a new project

Creating a new project in the application is a straightforward process that can be initiated by clicking on the "Create New Project" option under the "Window Element 2" menu. This will open a dialog box that allows users to specify the name:

<img src="img/NewProjectWindow.png" alt="alt text" style="display:block;margin:auto;width:70%;"></img>

Once a new project has been created, it is automatically loaded into the workspace, 
where it can be accessed and edited using the various tools and options provided by the application. 
One way to begin working on the project is to use the tree view element, 
which provides a hierarchical view of the project's components. One of the 
first steps in working with a new project is to edit the database paths, which 
can be accomplished by selecting the appropriate nodes in the tree view and 
modifying their properties.

<img src="img/ProjectLoaded.png" alt="alt text" style="display:block;margin:auto;width:70%;"></img>

After setting the database paths, additional options and settings related to running simulations and building 
scripts become available within the application.

## Scripting

Scripting is a powerful automation tool that can help users to optimize 
their workflows and perform complex simulations and calculations more 
efficiently. However, like any scripting tool, it requires users to learn 
the basic commands and syntax in order to use it effectively. By familiarizing 
themselves with the scripting language and its capabilities, users can create 
custom scripts that automate repetitive tasks, perform advanced calculations, 
and integrate with other software and tools. To get started with scripting in 
the framework, users can refer to the comprehensive scripting guide available 
in the wiki, which provides detailed information on the scripting language, 
examples of common scripts, and best practices for scripting within the 
framework.

To start scripting, users have two options: they can either open an existing script 
or create a new one. When creating a new script, the framework provides a starting 
template that loads all the basic elements needed for scripting and also includes a 
line of code that creates a new project. These options are available under the Window 
Element 3, which can be accessed from the main menu or toolbar. Additionally, class and
other scripting element information is displayed under the information tab located within 
the window element 4.

<img src="img/NewScriptWindow.png" alt="alt text" style="display:block;margin:auto;width:70%;"></img>

Once a script has been created, it can be executed by clicking on the Run button, 
which is located within the scripting interface under the Window Element 3. As the 
script is running, users can monitor its progress and receive feedback on its status 
by selecting the Output tab, which is located within Window Element 7. This tab displays
additional callback information that can be used to track the script's progress and 
identify any errors or issues that may arise during execution. If needed, users can also 
stop the script at any time by clicking on the Stop button, which is located next to the 
Run button within the scripting interface.

## Key Charting elements

Depending on the level of the project that is selected within the treeview interface, 
users can access a variety of different charting and editing options to help them 
visualize and analyze their data. For example, when viewing individual elements or 
phases within the project, users can choose from several different charting visualization 
options, including spider plots, project maps, and phase plots. These tools provide 
different ways to visualize and understand the data, allowing users to explore their 
results in more detail and identify patterns or trends that may not be immediately 
apparent from the raw data alone.

### Project Map

Please note that loading the project map can be a time-consuming process, 
and this is an issue that our development team is currently working on addressing 
in future versions of the software. Despite this, the project map is a valuable tool 
that can provide users with a detailed view of precipitation sizes for all phases, 
among other information.

<img src="img/ProjectMapExample.png" alt="alt text" style="display:block;margin:auto;width:70%;"></img>

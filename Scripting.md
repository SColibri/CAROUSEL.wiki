# Scripting

LUA scripting is used for extending functionality to the framework and give more freedom to the user. The framework loads a library written in LUA, where all base functions and classes are defined, and therefore all scripts should begin by using the following statement:

```LUA
require"AMFramework"
```

Warning: Functions and classes can be overwritten by the user using LUA scripting, and it is important to note that this can modify the core functionality of the framework.

## Index

- [Base functions](#base-classes)
- [Base classes](#base-classes)
> * [AMRange](#amrange)
> * [Project](#base-classes)
> * [Elements](#elements)
> * [ActivePhases](#activepahses)
> * [Case](#case)
> * [ElementComposition](#elementcomposition)
> * [ScheilConfiguration](#scheilconfiguration)
> * [EquilibriumConfiguration](#equilibriumconfiguration)
> * [PrecipitationPhases](#precipitationphases)
> * [PrecipitationDomain](#precipitationdomain)
> * [HeatTreatment](#heattreatment)
> * [HeatTreatmentSegment](#heattreatmentsegment)
- [Scripting examples](#scripting-examples)

## Base functions
Please refer to the documentation for a complete list of all base functions that are available.

## Base classes
#### AMRange
AMRange specifies a ranged value and it can be initialized as follows:

```lua
range = AMRange:new{}
range:add_range(1)
range:add_range("1-5:1")
range:add_range({1,2,3,4,5})
```

AMRange will output the following discrete values; 1,1,2,3,4,5,1,2,3,4,5

AMRange is intended to be used instead of a numeric value for templated objects, for example:

```lua

range = AMRange:new{}
range:add_range({1,2,30})

range2 = AMRange:new{}
range2:add_range(1-5:1)

-- create new case and use as template, NOTE: you cannot save templated objects e.i objects with ranged values
local caseTemplate = Case:new{Name = ""}
caseTemplate:find_composition_ByName("element1").value = range
caseTemplate:find_composition_ByName("element2").value = range
caseTemplate:find_composition_ByName("element3").value = range2
caseTemplate:find_composition_ByName("element4").value = 50

-- use template on any function that accepts object templates e.g:
project:create_cases(caseTemplate)

```

#### Project
The project level is the highest level of the hierarchy, any modification on this level will cause all lower nodes to reset and delete al dependent data, since the configuration on the top level changed, all dependent nodes need to restart the simulation.

Creating a new project:
```lua

-- Create a new project object
-- If the project name exists, the project gets loaded. Note that any modification to the project level can remove existing simulation data.
project = Project:new{Name = "Project Name"}

-- Select elements, elements have to be available in the selected database.
project:select_elements("al mg si ti cu fe zn va")

-- Set reference element, this marks the element to be a free variable.
project:set_reference_element("al")

```

<details>
<summary>Project parameters</summary>

```lua

   --Object identifier default '-1'
   self.ID = ID or -1 
   -- Project Name
   self.Name = Name or "Empty project"
   -- DLL name used for running the simulations, this changes each execution
   self.API = API or ""
   -- Third party software name used for running the simulation
   self.ExternalAPI = ExternalAPI or ""
   -- List of elements selected for this project
   self.selectedElements = selectedElements or {}
   -- List of cases contained and managed by the project
   self.cases = cases or {} --@TYPE Case

   --Active Phases
   -- List of phase objects marked as active phases
   self.ActivePhases = {} --@TYPE ActivePhases
   -- Equilibrium or scheil configuration
   self.ActivePhasesConfig = {}
   -- Element composition used for calculating active phases
   self.ActivePhasesElementComposition = {}
```
</details>

<details>
<summary>Project functions</summary>

```lua

-- Create a new project object
Project:new{}

-- Initialize and create a new project object, creating a project this way, allows the framework to load automatically any existing information. This can be done ByID or ByName eg:
Project:new{Name = "Project Name"}
Project:new{ID = 1}

-- Removes all selected elements
Project:clear_selected_elements()

-- Input : string
-- Output : Number
-- Returns Index for the element name, -1 when no index was found
Project:get_element_index(elementName)

-- Output : Number
-- Returns index of reference element
Project:get_reference_element_index()
Project:composition_setReference()

-- Output : Element
-- Returns Element object
Project:get_reference_element()

-- Adds Case object to project. Adds project ID reference to Case object
Project:add_case(caseObject)

-- Input : Table
-- Sets composition for finding active phases of this system, two ways to set composition. Example, supose you have two elements selected:
-- #1: eg. {AL = 99, SI = 1} or {LA = 99} // using this method you can set components individually or by list
-- #2: eg. {99, 1} // you have to declare all compositions and in same order as declared in 'project:select_elements'
Project:active_phases_set_composition(In)

-- Input : string
-- Output : ElementComposition
-- Returns a ElementComposition based on nameObj, if no object was found it returns 'nil'
Project:find_composition_ByName(nameObj)

-- ||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||
-- ||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||||

-- .......................................................................................
--                                   Calculations
-- .......................................................................................

-- Obtains all active phases, it uses the active phases configurations
Project:get_active_phases() 

-- Runs all heat treatment simulations declared on all cases contained by the project.
Project:get_heat_treatments()

```
</details>

#### Elements
Element objects contain the element names that are available from the databases that have been used. Al elements are assigned a unique identifier once they are loaded.

Using an element Object:
```lua

-- Load an element, if element exists, ID of the element object is > 1
element = Element:new {Name = "AL"}

```

<details>
<summary>Element Parameters</summary>

```lua
   --Object identifier default '-1'
   self.ID = ID or -1
   --Element Name
   self.Name = Name or ""
```

</details>

<details>
<summary>Elementfunctions</summary>

```lua

```

</details>

#### ActivePhases
#### Case
#### ElementComposition
#### ScheilConfiguration
#### EquilibriumConfiguration
#### PrecipitationPhases
#### PrecipitationDomain
#### HeatTreatment
#### HeatTreatmentSegment

## Scripting examples
<details>
<summary>Configure databases</summary>

```lua

--Create a new framework object
framework = Framework:new{}

-- set database file path
framework.configuration.Thermodynamic_database= "C:\Program Files\MatCalc 6\database\thermodynamic\mob.ddb"
framework.configuration.Physical_database= "C:\Program Files\MatCalc 6\database\physical\mob.ddb"
framework.configuration.Mobility_database = "C:\Program Files\MatCalc 6\database\diffusion\mob.ddb"

-- Save configuration
framework.configuration:save()

-- IMPORTANT: Save elements and phase into local database, if the database 
get_elementNames()
get_phaseNames()

```

</details>

<details>
<summary>Scheil simulation</summary>

```lua
-- Create a project object
project = Project:new{Name = "Equilibrium example"}
project:select_elements("al mg")
project:set_reference_element("al")

-- Create a new case
case = Case:new{Name = "This is a new case"}
project:add_case(case) -- Add case to project.
project.cases[1]:select_phases("LIQUID FCC_A1")
project.cases[1]:set_composition("")
project:save()

-- Scheil configuration
case.ScheilConfiguration.StartTemperature = 700
case.ScheilConfiguration.EndTemperature = 25
case.ScheilConfiguration.StepSize = 1
case.ScheilConfiguration.Min_Liquid_Fraction = 0.01

depPhase = Phase:new{Name="LIQUID"}
case.ScheilConfiguration.DependentPhase = depPhase.ID
case.ScheilConfiguration:save()

-- run scheil simulation
case.ScheilConfiguration:run()

```

</details>

<details>
<summary>Equilibrium simulation</summary>

```lua

```

</details>

<details>
<summary>Precipitation kinetics</summary>

```lua

```

</details>
# Scripting

LUA scripting is used for extending functionality to the framework and give more freedom to the user. The framework loads a library written in LUA, where all base functions and classes are defined, and therefore all scripts should begin by using the following statement:

```LUA
require"AMFramework"
```

Warning: Functions and classes can be overwritten by the user using LUA scripting, and it is important to note that this can modify the core functionality of the framework.

## Index

- [Base functions](#base-classes)
- [Base classes](#base-classes)
> * [Project](#base-classes)
> * [Database](#database)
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
- Scripting examples

## Base functions
Please refer to the documentation for a complete list of all base functions that are available.

## Base classes
#### Project
The project level is the highest level of the hierarchy, any modification on this level will cause all lower nodes to reset and delete al dependent data, since the configuration on the top level changed, all dependent nodes need to restart the simulation.

#### Database
#### Elements
#### ActivePhases
#### Case
#### ElementComposition
#### ScheilConfiguration
#### EquilibriumConfiguration
#### PrecipitationPhases
#### PrecipitationDomain
#### HeatTreatment
#### HeatTreatmentSegment
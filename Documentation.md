# Using the tool
¯\_(ツ)_/¯

*Implemented features:*
* Command line input
* Command line output
* Simulate the system for a single set of parameters
* Load default engine configurations from a file (.ini)

*Intended features:*
* GUI input
* Graphical output (Graphs and/or visual representations of the system)
* Simulate the system over a range (for graphs)
* Load and save engine configurations from/to a file (.ini)

# Code structure
## Classes
Objects of each class may have user-defined attributes, derived attributes, and/or properties. These designations are only relevant in terms of the code theory for this tool.

> *User-defined attributes* are set when the instance of an object is created, and represent intensive properties like specific heat ratio or density. These attributes are not intended to be modified after an instance is created.

> *Derived attributes* are not able to be modified by the user and are defined using other attributes or properties of the object. These attributes allow extensive properties and certain object parameters to be retrieved by a get() method, mostly for convenience. Derived attributes usually define extensive properties like mass or area.

> *Properties* are easily modified by methods or the user. Properties are intended for parameters that are often changed (during an iterative calculation, for example).

### Prop
This class defines propellant objects. Each instance has attributes for the gas properties specific to that type of propellant. Gas properties include specific heat ratio *k* and molecular weight *mMol*. The propellant specific gas constant *R*.
# Properties

Class properties are declared in CIM2 using a four-member tuple which define the property name, type, cardinality, and provide documentation:

    ('property_name', 'property_type', 'cardinality', 'docstring')

where

* `property_name` is what you expect ... it's the name of a property/attribute
* `property-type` is one of
  * A basic type from `str`, `datetime`, `int`, `float`, `bool`
  * A cim type of the form `package.class_name` where `package` is a defined CIM package and `class_name` is defined within it. In this case, the target `property_type` instance is *composed* into the parent class.
  * A reference to a remote resource of the form `linked_to(package.class_name)` denoting that the property_name points to a remote CIM document of type `class_name` from CIM package `package`.
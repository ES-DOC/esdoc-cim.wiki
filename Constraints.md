# Constraints

This page lists the constraints that are understood by the CIM2 schema formalism

#### Closed Enumerations 
By default a property which is linked to an enumeration like this 

    'properties':[
        ('property','enumeration','1.1','some enumerated property') 
     ] 

has an open enumeration, but the schema needs a mechanism for constraining enumerations to be closed.  The proposed syntax to close the enumeration on this property like this:

    'constraints':[
        ('property','enum not extensible')
    ]

#### Cardinality 
A constraint can be used to override the cardinality on a property. So that something declared like this:

    'properties':[
        ('property','some_type','0.N','some interesting property') 
     ] 

can have the cardinality constrained to remove the property in a subclass or to require it as in the following examples:  

    'constraints':[
         ('property','cardinality', '0.0')
    ]

or

     'constraints':[
        ('property','cardinality', '1.N')
     ]
# Constraints

The ES-DOC meta-programming ontology schema formalism (as applied to CIM v1 & CIM v2) supports the notion of constraints.  A constraint applies to a named property with in a class definition.  Each declared constraint mutates either the class interface, the instance constructor, and / or instance validation.  

#### Regular Expression 

A class property value can be constrained using a regular expression.  The pyesdoc library subsequently enforces the reg-ex during validation:

    'properties':[
        ('property-name', 'regex', 'a-regular-expression') 
     ] 

#### Closed Enumerations 
By default a property which is linked to an enumeration like this 

    'properties':[
        ('property','enumeration','1.1','some enumerated property') 
     ] 

has an open enumeration, but the schema needs a mechanism for constraining enumerations to be closed.  The proposed syntax to close the enumeration on this property like this:

    'constraints':[
        ('property',extensible=False)
    ]

(NB: An alternative formalism exploiting a modification of the cardinality was discussed - see the section on cardinality on the [[Properties]] page, it might be that version will be preferred.) 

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

#### Value

In some cases a sub-class can constrain a super-class by imposing a value on the property. This is most likely to happen in an extension vocabulary (which will generally use a different, more compact, syntax), so we don't expect to see this often (if at all) in the main schema. However, the logic needs to be supported since in principle any extension vocabulary could be written using the main schema formalism, so it is defined here.

Consider a property with, for example, a name which we want to constrain in the sub-class

    'properties':[
        ('name','str','0.1','the name of something, e.g. a scientific process') 
     ] 

It could be constrained in the sub-class as follows:

    'constraints':[
        ('name','value', 'Cloud Physics')
    ]

When the parent property can have multiple values as in this case:

    'properties':[
        ('processes','science.process','0.N','The set of simulated processes') 
     ] 

the situation is more complicated, since we might either want to fix the list of possible values, or we might still want it to be extensible. These two options are supported with the following alternate constraint declarations:

    'constraints':[
        ('process','value', ['cmip6.clouds','cmip6.radiation'], extensible=False)
    ]

or 

    'constraints':[
        ('process','value', ['cmip6.clouds','cmip6.radiation'], extensible=True)
    ]
(NB: In this example `cmip6.clouds` and `cmip6.radiation` would have to be `cmip6` extension subclasses of `science.process` declared and defined elsewhere.)

These last two examples could be dealt with by additional constraints on cardinality, but that seems clumsy!

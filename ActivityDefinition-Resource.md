# Problem Statement

How do we describe "templates" for activities being performed in plan definitions?

Possible approaches considered:
* Pure expressions - Very flexible, but difficult to author and implement
* Intent resources with dynamic values - Problematic due to the difficulty of representing definitions with intent resources (constraint violations, inapplicable elements/element types, etc)
* Conceptual descriptions inline (i.e. who, what when, where) - Simple, but doesn't enable reuse of activity definitions, and still needs to be combined with dynamic values to meet use cases
* Specific definitional resources - Problematic due to the amount of maintenance involved
* Single definitional resource (ActivityDefinition) - Provides reuse, strikes a balance between the complexity of specific resources, and the inadequacy of just conceptual descriptions

# ActivityDefinition Content
* ModuleMetadata - Same as any other knowledge asset?
* Library - References to any logic involved in the definitions
* Category - The general category of activity - determines "apply" behavior (communication, diet, drug, etc)
* Code - The specific code representing the type of activity
* Timing - The timing of the activity
* Location - The location of the activity (reference to a Location resource, which can be used to describe "kinds" of locations, rather than specific locations)
* ParticipantType - The types of participants in the activity
* Product - The kind of thing in the activity (i.e. Medication, Substance)
* Quantity - The amount of the thing (i.e. dose) - TODO: Need a DosageInstruction data type
* Description - A description of the activity



# Goals

Define a resource that can support description of a broad range of "clinical workflow enabling" assets including: Order Set, Protocol, Guideline, Pathway, Order Template, Care Plan Model

* Initial focus is on OrderSet (the description of a point-in-time application of a group of related activities) and Protocol (the description of an application of a group of related activities over some period of time)
* Related to Documentation Template, Library, Decision Support Rule, Group, Questionnaire
* Separate from (though linked to): Care Plan and specific proposals/plans/orders/events
* Definitional (in RIM-speak DEFN, not INT or EVN mood), potentially application, but not decided for a particular patient or a specific time-frame
* Descriptive, not assertional: the resource is intended to capture statements such as "if the patient has a headache, prescribe aspirin", but not statements like "aspirin treats headache"
* Can be imperative (explicit specification) and adaptive (based on context and circumstances)
* Can be detailed (Prescribe 100 90MG tablets of Aspirin) or general (Prescribe Aspirin)

# Resource Name

* The intent is to capture descriptions of "clinical workflow templates"
* These templates may be patient-focused, or they may be independent of any particular patient (i.e. a specimen management protocol), or they may be a mixture of the two (i.e. a research trial protocol)
* PlanDefinition is the straw man because this captures the broadest range of intended usages while also clearly indicating a definitional resource

# Resource Content

* ModuleMetadata - Same as any other Knowledge Asset resource
* Library - References to logic, if any
* Activities - Hierarchical series of activities to be performed
    * Identifier
    * Description/Documentation
    * Applicable Conditions
    * Triggering Information
    * Behavior - At Most One, Exactlyl One, All, None
    * Related Activities - specifying when this occurs with respect to other activities
    * Sub Activities - for "group activities"
    * Activity detail - the definition of the activity to be performed


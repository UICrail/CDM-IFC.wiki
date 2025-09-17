# General
## Sources
IfcOwl is the generic name for RDF/OWL equivalents of IFC, which is originally formulated in EXPRESS. IfcOwl was initially proposed in 2016 by Pieter Pauwels and Walter Terkaj.

IfcOwl is documented [[here|https://technical.buildingsmart.org/standards/ifc/ifc-formats/ifcowl/]] on the buildingSMART website.

Provisional version used here, matching IFC 4.3 ADD2, is [available on this website](https://cramonell.github.io/ifc/ifcowl/IFC4X3_ADD2/actual/index-en.html#IfcObjectDefinition_List).

## Alternatives
### Other ontologies for BIM
(about BOT)

### Other technologies: Labeled Property Graph
In 2023, Zhu Junxiang et al. proposed an alternative representation of IFC classes using a Labeled Property Graph ("LPG") implemented in Neo4J [[Zhu01]](#Zhu01).

We will not enter the "RDF vs. LPG" debate, only noting that the recent RDF updates brings both options that are already close even closer.

## Evolution
The announced evolution towards IFC 5 is documented in [the public IFC 5 Github](https://github.com/buildingSMART/IFC5-development/tree/main). IFC 5 is currently at alpha stage.

For serialization, the goal of IFC 5 is to evolve towards JSON while ensuring a transition from the current STEP format. For the modeling part, UML was evoked as a possible replacement for EXPRESS. The IFC 5 Github does not currently expose works in that field. On the other hand, sample serialized data in the Github identify their type by referring to a bSDD URL. bSDD itself can be seen as a a sort of ontology with a wider scope (not just IFC), abundant metadata (definitions, references), while Descriptive Logic aspects such as class and property hierarchies are textually described but not directly computable.

> Note: IFC makes extensive use of EXPRESS functions and rules. Such functions and rules were outside scope of IfcOwl in 2017 [[bSI01, sections 2.8 and 2.9]](#bSI01) and are not to be found in later versions. Functions and rules cannot generally be expressed in UML class diagrams and would require at least OCL (Object Constraint Language, specified under UML 1.1 ff. since 1997). Whether and when they could be implemented as SHACL shapes, complementing a future version of IfcOWL, is an open debate: roughly, SHACL can accomodate regular expressions and some conditionals, but a deeper analysis would be needed.

See also [Issue #44 on the IFC 5 Github](https://github.com/buildingSMART/IFC5-development/issues/44), where it appears that EXPRESS function and rules are not IFC5 top priority.

In the future, the most likely scenario(s) would be (__awaiting confirmation by bSI__):
* bSI maintaining IfcOwl in parallel to other formal representations (EXPRESS schema...) and Web publication (bSDD), requiring a limited update of the model transformation principles (EXPRESS to OWL) and tools.

# Encountered issues

## IfcOwl alone

Loading IfcOwl 4.3 ADD2 in Protégé reveals 27 unsatisfiable classes (reasoner: Pellet or HermiT). Importing IfcOwl into another ontology tool (Eddy 3.7, using embedded HermiT) leads, as expected, to the same result.

Some problems arise from the handling of reverse properties, when the direct properties domain are disjoint classes: this would be a minor and easily corrected "bug". However a quick fix does not seem advisable, as we will see below.

## Interfacing IfcOwl with other CDM components

Several aspects are under consideration:

* **Adapters**: lightweight ontologies will be needed to create semantic links between IFC and other models. This is not a weakness of the system, but the (moderate) price to pay for federating models: as ontologies were developed independently of each other, they naturally overlap on some subjects (time, space, units...) and do not reference each other. Their joint usage requires explicit, formal, managed relationships to be established a posteriori. Adapters may introduce some extra classes, but mainly would make use of class relationships (subclassOf, equivalentClass), class extensions, and subproperties of already existing properties.
* **Aggregation tools:** in order to use IFC with other models, users have to specify which models (or parts of models) to use. Another project, [OntoJSON](https://github.com/Airy59/OntoJSON), provides an application allowing users to define the perimeter of relevant models and ensure they are a coherent whole. In addition, OntoJSON allows to derive a fully conformant JSON schema for practical use, even though the preferred (but less popular) option would be to use a suitable RDF serialization (Turtle, N-Triples, binary...).
* **IfcOwl itself**: the EXPRESS to OWL transformation result was initially intended to be a "true copy" of the standard IFC schema. Some adaptations had to be performed because of fundamental differences between the modelling languages, or because some widespread notions found in the IFC schema (quantities, units) should no longer use bespoke artefacts (xsd:decimal rather than IfcReal), for the sake of interoperability.

## Reshaping IfcOwl

### Modeling language gap: EXPRESS vs. OWL

**Overall language expressiveness**: given the foreseen scope and usage of IFC data, the choice of [EXPRESS (ISO10303-11:2024)](https://www.iso.org/standard/38047.html) looks in retrospect a sound one. The expressiveness of EXPRESS compares favourably to UML2.5 class diagrams + OCL (Object Constraint Language), and its text format is more stable and more easily parsed than UML XMI.

In the same context, OWL + SHACL (for constraints) is more than sufficiently expressive. Exception is the function and rule definition that is currently a primitive of EXPRESS, and to which the reasoning capabilities of OWL are not an exact equivalent (SPARQL extensions of SHACL could be put at use to emulate EXPRESS functions, if at all needed; SWRL rules also could be envisaged if absolutely needed).

**Property definition and handling**:
- in EXPRESS, attributes are scoped by their containing entity; in OWL, properties (matching EXPRESS attributes) are first-class entities that can be constrained according to the class (matching EXPRESS entity) that uses them.
- EXPRESS is much less restrictive when it comes to mix types and entities, while OWL strictly separates data properties from object properties.

Bottom line is, OWL is much more economic in expressing attributes / properties, since their definition is separated from their usage. Here, the EXPRESS to OWL conversion shall have to balance OWL expressive power with similarity to the original EXPRESS schema.

### Quantities and Units

Over time, the IFC schema provides a comprehensive description of quantities and units, for which there would be now more or less "standard" solutions like the QUDT or UCUM ontologies.

Relinquishing the proprietary quantities and units description would be an important first step towards enlarging the usage of IFC. Maintaining the proprietary description and moving it to OWL is not appealing though, given the peculiarities of our formal languages: EXPRESS allows to mix types and entities in SELECT statement, providing the user with the possibility of valuing a length with an object or with a data type for instance. Opposite to that, OWL strictly separates object properties form data properties.

### Proposals

**EXPRESS to OWL transformation of the IFC schema**:

There is no pre-existing, available, general-purpose EXPRESS to OWL model transformer.

The transformer initially proposed by Pauwels, Terkaj &al., while still functional, is not publicly available.

Another transformer is under development for the purpose of the MOTIONAL project and other projects. It is on [GitHub](https://github.com/Airy59/EXPRESStoOWL) and will be made public (EUPL 1.2 or similar license) in due time.

**Further research**:
We remind the initial ambition of IfcOwl, which was to provide a full equivalent formulation of the IFC schema standard (published in EXPRESS).

When formal languages are different, models can hardly be called equal (as in "bitwise equality"), how should be "full equivalent" be understood?

- In a formal way, such as "demonstrated possibility of round-tripping"?
- In a semantic way, such as "presenting the same notions (concepts, relationships)", up to isomorphism?
- In a practical way, such as "equally adequate for a range of usages"?

These questions may need concrete, clear, and usable answers in the context of system certification.

# References

<a id="bSI01"></a>[bSI01]: buildingSMART final standard: The IfcOWL ontology. Published by buildingSMART International on March 29, 2017.

<a id="Zhu01"></a>[Zhu01]: IFC-graph for facilitating building information access and query, Zhu Junxiang & al., in Automation in Construction 148 (2023) 104778


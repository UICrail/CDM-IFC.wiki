# Purpose

The Alignment MVD (Model View Definition) is currently documented in the Ifc4.3 spec, and under approval.

In IFC, MVDs are subsets of the IFC Schema complemented with rules for usage that are not formally available in the IFC schema. Quoting from [the IFC 4.3ADD2 public website](https://ifc43-docs.standards.buildingsmart.org/IFC/RELEASE/IFC4x3/HTML/property/Scope.htm):
> A particular MVD is defined to support one or many recognized workflows in the construction and facility management industry sector. Each workflow identifies data exchange requirements for software applications. Conforming software applications need to identity the model view definition they conform to.

MVDs are distinct from the IFC schema, and part of the IFC standard. MVDs are not supposed to re-interpret the concepts defined in the IFC Schema.

MVD are delivered in different formats (see source (2) below). In the case of IfcAlignment, the draft MVD is integrated in the online documentation if IFC4X3 (see source (1)).

For the purposes of the CDM development:
* some parts of IFC schema integrated into the Alignment MVD are not relevant (e.g. list of materials: we focus on design rather than construction).
* other parts of the IFC schema are relevant but overlap with other CDM components that are given priority in the context of the current Project. It is not part of the Project to arbitrate and eliminate overlaps, since such elimination can only be a long-term goal for CDM governance.

_Note: eliminating overlaps between models is not necessary and might even not be recommendable - this is definitely a subject to be further investigated in the course of governance discussions. Our current Project focus is semantic alignment and safe transformations between models, using adapters (light interfaces) rather than eliminating anything, which is the reasonable and indispensable short-term option._

# Sources

See following bSI sources:
1. [The MVD documentation](https://ifc43-docs.standards.buildingsmart.org/IFC/RELEASE/IFC4x3/HTML/concepts/content.html)
2. [The "MVD database"](https://technical.buildingsmart.org/standards/ifc/mvd/mvd-database/)

# Contents

The list of features follows source (1). The section numbers in brackets reflect those in source (1). Only those sections that are relevant to Alignment are listed here. The "short descriptions" are derived from original bSI online documentation, with some cuts and highlights.

## Object Assignment (4.1.1)

| Feature | Short description | Status | Comments |
| ---- | ---- | ---- | ---- |
| Alignment grouping | IfcAlignment grouped into IfcGroup | used (TODO: provide examples) |
| Component to distribution system | (another reified grouping) | replaced | replaced by sRSM topology, which is very close but railway-specific |
| Port to distribution system | (another reified grouping) | replaced | sRSM topology has its own "ports" |
| SurveyElements grouping | The assignment of survey annotations, such as point and lines, to a group. The template can be used when the order of the elements is irrelevant, for example for point clouds or collections of survey string lines. For ordered list of survey elements, use the Survey Elements Nesting template. | not used |  |
| Group assignment | The Group Assignment establishes an arbitrary collection of objects within a group. The grouping relationship does not apply any other meaning then grouping objects under some aspect. It is non-hierarchical, that is objects can be grouped into different logical groups, and it does not interfere with other relationship concepts, such as ObjectAggregation. | ? | |


## Object association (4.1.2)

| Feature | Short description | Status | Comments |
| ---- | ---- | ---- | ---- |
| Classification association | The concept Classification Association describes how objects and object types can be further described by associating references to external sources of information. | not used | |
| Material association | Any product or product type can have associated materials indicating the physical composition of an object. | not used | |

## Object attributes (4.1.3)

| Feature | Short description | Status | Comments |
| ---- | ---- | ---- | ---- |
| Object predefined type | Many object occurrences have an attribute named PredefinedType being a specific enumeration. | used | (TODO: provide examples) |
| Object user identity | An object may be labeled for human identification where the Name may indicate a well-known identifier. | not used | RDF identifiers, labels (human-readable), comments provide equivalent functionality |
| Revision control | While objects may reflect a final state, they may also be continually revised over the course of a project lifecycle and reflect transient state. For scenarios of multiple users making updates to the same information, there is a concept of local copies of information based upon a shared repository supporting multiple users. Such shared repository is often referred to as a model server. A model server is similar in concept to a document revision server, but is able to identify changes declared on a per-object basis rather than inferring changes from differences in text. A model server has a concept of revisions on a per-project basis, where each revision consists of a set of changes to contained objects by a particular user at a particular time. | replaced | General caveat: objects in the real world have a lifetime; objects (as IT artefacts) have another one, and the correspondence between these must be carefully thought over and documented. Concerning the time-dependency, RDF/OWL offers two basic possibilities: using temporal objects, and using timestamps to annotate properties. In the particular case of observations, specifications, or predictions, the SSN model is the preferred presentation. Concerning provenance of information, the provenance ontology (PROV-O) is generally used. In both cases, an adapter and transformation rules could be envisaged. |
| Software Identity | IfcRoot has a GlobalId attribute, of type IfcGloballyUniqueId (a GUID; a 128-bit number) | replaced | RDF/OWL uses URIs. Introducing a GUID property for backward IFC compatibility can of course be envisaged (1) |

## Object composition (4.1.4)

| Feature | Short description | Status | Comments |
| ---- | ---- | ---- | ---- |
| Alignment aggregation to Projects | Every IfcAlignment **must** be related to IfcProject using the IfcRelAggregates relationship - either directly or indirectly. The indirect case is when a child alignment is aggregated to a parent alignment. In this case, only the parent alignment must be related to IfcProject. | IfcProject is subclass of (abstract) IfcContext which should be the connection point to other ontologies; see [IfcContext page](IfcContext)  | [IfcProject](https://ifc43-docs.standards.buildingsmart.org/IFC/RELEASE/IFC4x3/HTML/lexical/IfcProject.htm) "establishes the context for information to be exchanged or shared, and it **may** represent a construction project **but does not have to**. The IfcProject's main purpose in an exchange structure is to provide the root instance and the context for all other information items included." |
| Element composition | Provision of an aggregation structure where the element is part of another element representing the composite. The part then provides, if such concepts are in scope of the Model View Definition, **exclusively** the following: **Body Geometry** — The partial body shape representation and its placement; **Material** [...]. The part may also provide [...] Property Sets [and] Quantity Sets. The part should not be contained in the spatial hierarchy, i.e. the concept Spatial Containment shall not be used at the level of parts.[...] | | |
| Element decomposition | Provision of an aggregation structure where the element, representing the composite, is decomposed into parts represented by other elements. The composite then provides, if such concepts are in scope of the Model View Definition, exclusively the following: **Product Placement** — the common object coordinate system to which the parts are placed relative. By default the following constraints apply to an element being decomposed by Element Decomposition: Body Geometry — **composite is constructed from the sum of the Body Geometry of the parts**; the composite shall not have an own Body Geometry [...].
 | | |

## Object connectivity (4.1.5)

## Object definition (4.1.6)

## Product shape (4.1.7)

## Product type shape (4.1.8)

## Project  context (4.1.9)



(1) Note that URIs and GUIDs behave similarly: while each "object in the world" will be assigned at most one URI resp. one GUID in a particular application or database, and two distinct objects in the same application or database will get distinct URIs resp. GUIDs, one cannot assume that these URIs or GUIDs are unique for a given "object in the world" (no "unique name assumption"). Precautions may and should be taken to avoid multiple naming, for practical reasons. In RDF/OWL, property owl:sameAs expressed the fact that two URIs relate to the same object.



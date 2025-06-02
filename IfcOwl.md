# General
IfcOwl is the generic name for RDF/OWL equivalents of IFC, which is originally formulated in EXPRESS. IfcOwl was initially proposed in 2016 by Pieter Pauwels and Walter Terkaj.

IfcOwl is documented [[here|https://technical.buildingsmart.org/standards/ifc/ifc-formats/ifcowl/]] on the buildingSMART website.

Provisional version used here, matching IFC 4.3 ADD2, is [available on this website](https://cramonell.github.io/ifc/ifcowl/IFC4X3_ADD2/actual/index-en.html#IfcObjectDefinition_List).

# Encountered issues
## IfcOwl "per se"
Loading IfcOwl 4.3 ADD2 in Protégé reveals 27 unsatisfiable classes (reasoner: Pellet or HermiT). Importing IfcOwl in RSM in another tool (Eddy 3.7, using HermiT) leads to the same result.

## Interfacing IfcOwl with other CDM components
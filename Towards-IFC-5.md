IFC5 (as of June 2024) is published by buildingSMART International under [the IFC5 development GitHub](https://github.com/buildingSMART/IFC5-development). It is an alpha version.

# Main features
## Schemes
The IFC5 scheme is expressed in TypeSpec (IFC4: EXPRESS). Serialisation uses JSON (IFC4: STEP). The JSON schema against which the JSON files can be checked is generated from the TypeSpec scheme.
## Semantics, with examples
In IFC4, the semantics are encoded by the EXPRESS schema, the bSDD repository, and IFC documentation
### EXPRESS schema
* Types (simple types, enumerations...)
* Entities (roughly equivalent to UML or OWL classes), e.g.
```express
ENTITY IfcAlignment
 SUBTYPE OF (IfcLinearPositioningElement);
	PredefinedType : OPTIONAL IfcAlignmentTypeEnum;
END_ENTITY;
```
### bSDD
[bSDD (buildingSMART Data Dictionary)](https://www.buildingsmart.org/users/services/buildingsmart-data-dictionary/) is
>buildingSMART’s service for sharing definitions for describing the built environment to help everyone use agreed and consistent terms.


## Rules and Constraints

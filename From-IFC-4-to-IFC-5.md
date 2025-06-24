IFC5 (as of June 2024) is published by buildingSMART International under [the IFC5 development GitHub](https://github.com/buildingSMART/IFC5-development). It is an alpha version.

# Main features
## Schemes
The IFC5 scheme is expressed in TypeSpec (IFC4: EXPRESS). Serialisation uses JSON (IFC4: STEP). The JSON schema against which the JSON files can be checked is generated from the TypeSpec scheme.
## Semantics, with examples
In IFC4, the semantics are encoded by the EXPRESS schema, the bSDD repository, and IFC documentation
### EXPRESS schema
* Types (simple types, enumerations...); IFC 4.3 ADD2 has 436 such types;
* Entities (roughly equivalent to UML or OWL classes), e.g.
```express
ENTITY IfcAlignment
 SUBTYPE OF (IfcLinearPositioningElement);
	PredefinedType : OPTIONAL IfcAlignmentTypeEnum;
END_ENTITY;
```
### bSDD
[bSDD (buildingSMART Data Dictionary)](https://www.buildingsmart.org/users/services/buildingsmart-data-dictionary/) is
>buildingSMART’s service for sharing definitions for describing the built environment to help everyone use agreed and consistent terms. bSDD provides access to information relating to other dictionaries, such as Uniclass.

Information stored in bSDD can be downloaded as JSON snippets. Third parties provide the possibility to download the whole bSDD contents in various formats; see for instance [Semantic bSDD by Ontotext](https://bsdd.ontotext.com/).

The bSDD entry for IfcAlignment for instance provides:
```json
{
    "classType": "Class",
    "referenceCode": "IfcAlignment",
    "parentClassReference": {
        "uri": "https://identifier.buildingsmart.org/uri/buildingsmart/ifc/4.3/class/IfcLinearPositioningElement",
        "name": "Linear Positioning Element",
        "code": "IfcLinearPositioningElement"
    },
    "hierarchy": [
        {
            "level": 1,
            "name": "Root",
            "code": "IfcRoot",
            "uri": "https://identifier.buildingsmart.org/uri/buildingsmart/ifc/4.3/class/IfcRoot"
        },
        {
            "level": 2,
            "name": "Object Definition",
            "code": "IfcObjectDefinition",
            "uri": "https://identifier.buildingsmart.org/uri/buildingsmart/ifc/4.3/class/IfcObjectDefinition"
        },
        {
            "level": 3,
            "name": "Object",
            "code": "IfcObject",
            "uri": "https://identifier.buildingsmart.org/uri/buildingsmart/ifc/4.3/class/IfcObject"
        },
        {
            "level": 4,
            "name": "Product",
            "code": "IfcProduct",
            "uri": "https://identifier.buildingsmart.org/uri/buildingsmart/ifc/4.3/class/IfcProduct"
        },
        {
            "level": 5,
            "name": "Positioning Element",
            "code": "IfcPositioningElement",
            "uri": "https://identifier.buildingsmart.org/uri/buildingsmart/ifc/4.3/class/IfcPositioningElement"
        },
        {
            "level": 6,
            "name": "Linear Positioning Element",
            "code": "IfcLinearPositioningElement",
            "uri": "https://identifier.buildingsmart.org/uri/buildingsmart/ifc/4.3/class/IfcLinearPositioningElement"
        },
        {
            "level": 7,
            "name": "Alignment",
            "code": "IfcAlignment",
            "uri": "https://identifier.buildingsmart.org/uri/buildingsmart/ifc/4.3/class/IfcAlignment"
        }
    ],
    "dictionaryUri": "https://identifier.buildingsmart.org/uri/buildingsmart/ifc/4.3",
    "activationDateUtc": "2024-01-12T00:00:00Z",
    "code": "IfcAlignment",
    "countriesOfUse": [],
    "definition": "For the purposes of IFC the English term 'alignment' defines three separate but closely interconnected concepts.",
    "name": "Alignment",
    "uri": "https://identifier.buildingsmart.org/uri/buildingsmart/ifc/4.3/class/IfcAlignment",
    "replacedObjectCodes": [],
    "replacingObjectCodes": [],
    "status": "Active",
    "subdivisionsOfUse": [],
    "uid": "f0f46021-4b22-4e3c-9d17-8854d90a4457",
    "versionDateUtc": "2024-01-12T00:00:00Z"
}
```

Thus we see that bSDD:
* has a scope overlapping with EXPRESS (no types, but additional dictionaries)
* works as a tree-like taxonomy for EXPRESS entities (with single parents)

### IFC 5 schema
The schema is under development (as of June 2025). The following snippet is published under bSI's [ifcx.dev GitHub](https://github.com/buildingSMART/ifcx.dev/blob/main/%40standards.buildingsmart.org/ifc/core/ifc%40v5a.ifcx), and used in the [IFC5 dev GitHub](https://github.com/buildingSMART/IFC5-development/tree/main).

```json
    "bsi::ifc::alignment": {
      "value": {
        "dataType": "Object",
        "objectRestrictions": {
          "values": {
            "segments": {
              "dataType": "Array",
              "arrayRestrictions": {
                "value": {
                  "dataType": "Object",
                  "objectRestrictions": {
                    "values": {
                      "ref": {
                        "dataType": "String"
```
(closing brackets omitted)


## Rules and Constraints

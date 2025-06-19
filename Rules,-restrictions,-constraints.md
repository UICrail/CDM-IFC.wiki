# Constraint Feature Comparison: EXPRESS vs. TypeSpec vs. JSON Schema vs. OWL2

| Feature                        | EXPRESS           | JSON Schema       | TypeSpec          | OWL2                                   |
|--------------------------------|-------------------|-------------------|-------------------|----------------------------------------|
| **Simple type constraints**    | Yes               | Yes               | Yes               | Yes (via `xsd` datatypes)<sup>1</sup>  |
| **Multiplicity/cardinality**   | Yes               | Yes               | Yes               | Yes (via `minCardinality`, `maxCardinality`) |
| **Reference constraints**      | Yes (rich)        | Limited           | Yes (templates)   | Yes (via `owl:ObjectProperty` restrictions) |
| **Subtype constraints**        | Yes (native)      | Limited           | Partial           | Yes (via `rdfs:subClassOf`, `owl:equivalentClass`) |
| **Complex business rules**     | Yes (WHERE, assertions) | No          | Partial (decorators) | Yes (via property chains, class expressions) |
| **Inter-property dependencies**| Yes               | Limited <sup>2</sup>  | Partial           | Yes (via `owl:propertyChainAxiom`, `owl:hasValue`) |
| **Polymorphism**               | Yes (subtypes)    | Limited           | Partial           | Yes (via class unions, intersections)  |
| **Formal semantics**           | No                | No                | No                | Yes (description logic)                |

<sup>1</sup> restrictions on xsd datatypes are fully supported by OWL2 Full, DL, and RL profiles.

<sup>2</sup> JSON Schema supports basic dependencies (e.g., `dependencies` keyword) but not value equality constraints without extensions.

# Definition of... Model View Definition (MVD)

The bSI website has a [page](https://technical.buildingsmart.org/standards/ifc/mvd/) defining MVDs and their purpose.

Some quotes (headers added):

## MVDs are standards

> In the world of openBIM, the Industry Foundation Classes (IFC) is the core standard that enables the exchange of structured building data across platforms. When focussing on just data exchange between software, subsets of the schema known as Model View Definitions (MVDs) are created. MVDs must be recognized for what they are: **separate standards in their own right**.

## MVDs are not just filters

> At a glance, an MVD might appear to be a simple filter or constraint applied to the broader IFC schema. But in practice, an MVD does much more. It defines:

    What data must be present (e.g., geometry, properties, relationships)
    What data must be excluded
    How entities are structured and related
    How concepts like classification, material assignment, and containment are applied

> This means an MVD is not merely a subset of IFC — it redefines how IFC is used for a specific context. In other words: an MVD is a standard for a specific use-case. This introduces the potential for deviation.

# Criticism and recommendations

The bSI website goes on listing some criticism about, precisely, actual "deviations" that were observed in currently available MVDs.

An outlook is then provided, on the same page, by bSI, and we quote it extensively below (not using the usual format for quotes, to keep the original presentation):

**How to define information requirements**

_To effectively define and exchange information, we must distinguish between two fundamentally different concerns:_

    _The set of primitives used in the actual information exchange — this refers to how the model is structured conceptually: what types of elements it includes, what properties are assigned, what relationships are formed, and how the data is grouped and classified. This is the part that matters to the end user, and it is the scope that can be fully described using Information Delivery Specifications (IDS)._
    _The organization of the model and its related data — this concerns the low-level technical encoding of the IFC file: which IFC entities are included, which representation types are used (e.g., swept solids vs. BReps), and how concepts are implemented in practice. This is largely invisible to the end user, but critical for software interoperability._

_In a well-governed standard, the end user should only have to care about the first — the data they need for their work. buildingSMART has introduced the ‘Information Delivery Specification’ (IDS) standard for this._

_The second should ideally be a stable and manageable profile of IFC, something that ensures consistency across tools without requiring domain experts to understand technical IFC internals._

_Unfortunately, this separation has not been well managed in IFC before IFC 4.3. The Coordination View in IFC2x3 was an early attempt to manage this by defining a checklist of in-scope and out-of-scope entities and resulting functional parts. With IFC4.3, we are returning to a similar approach, trying to make the technical footprint of each MVD more predictable and constrained. With IFC 5 we make the IFC standard itself modulair (which is similar to the functional parts)._

_This highlights again the importance of coordination of MVDs and IFC: only a clearly defined and coordinated standard can ensure that conceptual information requirements (as expressed in IDS) can be reliably implemented using consistent IFC primitives under the hood._

_With IDS users have the freedom to define exchange requirements however they want, while software vendors can be confident that they implement an MVD that guarentees interoperability._

# MVD formalism

MVDs can be delivered using 
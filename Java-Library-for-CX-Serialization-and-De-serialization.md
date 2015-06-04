# Definitions

## Aspect

An Aspect is the set of all Aspect Elements found in a CX stream.

## Aspect Fragment

An Aspect Fragment is a subset of all Aspect Elements found in an Aspect.

## Aspect Element

An Aspect Element is a single element of an Aspect. For example, a Edge Aspect Element is an Aspect Element with three data fields: id, source, and target.

# Representation of Aspects Elements

Each Aspect Element (such as a single node, edge, node attributes) is represented by its own class, implementing the AspectElement interface (which currently only enforces one method: `String getAspectName()`). 

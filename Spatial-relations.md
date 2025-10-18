Spatial relations define how two shapes relate to each other according to the [DE-9IM](https://en.wikipedia.org/wiki/DE-9IM) specification.

```go
relation, intersections := p.Relate(q)
relation.Disjoint()
relation.Intersects()
relation.Equals()
relation.Touches()
relation.Contains()
relation.Within()
relation.Overlaps()

// convenience functions based on Relate:
p.Intersects(q) // paths touch or overlap
p.Touches(q) // boundaries touch but paths don't overlap
p.Overlaps(q)
p.Contains(q) // implies that paths overlap
p.Intersections(q) // return list of intersections
```

## Examples
[![Path spatial relations](https://raw.githubusercontent.com/tdewolff/canvas/master/resources/docs/relation/relation.png)](https://raw.githubusercontent.com/tdewolff/canvas/master/resources/docs/relation/relation.png)
# Subdivision Surfaces
- Curved surfaces can be used to be represent animals parts, as most of them are not regular shapes.
- Subdivision can turn any polygon into a smooth surface; furthermore, continuity comes ‘for free’ for most polygons and is relatively easy to program.
- Loop Subdivision Scheme (for triangles only):
1. Compute locations of new vertices associated with each edge of triangle, by splitting the edge into a weighted half `V = 3/8 * (V1 + V2) + 1/8 * (V3 + V4)`.
2. Move the position of the old edge vertices `V’ = (1 - k * B) * V + B * (V1 + V2 + V3 + … + Vk); B = 3/8 * k for k > 3 and B = 3 / 16 for k = 3`.
3. Make smaller triangles with the new collection of vertices, with 1 triangle split into 4.
4. Place new vertex near edge.

# Corners Triangle Mesh Representation
- Geometry table G with implied index of (x, y, z) for vertices in the mesh.
- Vertex table V with implied index c with references to the G table, every 3 indexes is a triangle.
- Corner orders must be consistently clockwise.
- Triangle number: `c.t = (int)c / 3`.
- Next corner: `c.n = 3 * c.t + ((c + 1) % 3)`.
- Previous corner: `c.p = c.n.n`.
- Create opposites table O from table V where nested looping through table G, an entry is recorded if `a.n.v == b.p.v && a.p.v == b.n.v` where a and b are corners from the outer and inner loop respectively.
- Corner left: `c.l = c.p.o`.
- Corner right: `c.r = c.n.o`.
- Corner swing: `c.s = c.n.o.n`.
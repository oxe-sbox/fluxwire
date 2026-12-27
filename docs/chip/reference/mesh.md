# Mesh

<!-- Generated from the addon by its docs tool. Changes made here are overwritten. -->

[Chip reference](README.md)

Shapes built from points, for holograms: Mesh.Create( points ) gives a Mesh, Hologram.FromMesh shows it.

### `Mesh.Create(points: table)`

Gives: `Mesh`

A mesh from a list of Vector3, three for each triangle, measured from where its hologram will stand. A triangle is seen from the side its corners run counter-clockwise on; list it both ways round to see it from both. At most 500 triangles; a list that is no whole number of triangles is an error.

*Runs on the server; costs 10 steps.*

### `Mesh.Triangles`

Gives: `number`

How many triangles it has; a mesh takes 500.

*Runs on the server.*

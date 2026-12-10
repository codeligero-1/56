# 2D Computer Graphics and Transformations

[Open the Jupyter notebook](./Untitled.ipynb)

This notebook uses a house-shaped pentagon with five vertices to demonstrate how coordinate geometry and linear algebra can represent and manipulate 2D shapes. The vertices are stored as coordinate vectors in a NumPy array, and a matrix is applied to every vertex to transform the polygon. Matplotlib plots the original shape and its transformed versions.

## Mathematical concepts

- **Vectors and matrices:** Each vertex is a point \([x, y]\). The notebook stores points as row vectors and applies a transformation as `points @ matrix.T`, which corresponds to the usual column-vector convention \(Mp\).
- **Linear transformations:** Four 2×2 matrices demonstrate scaling, counterclockwise rotation about the origin, reflection across the y-axis, and horizontal shear. These transformations preserve the origin and do not include translation.
- **Composition and order:** The notebook applies non-uniform scaling and rotation in both orders. The resulting shapes differ, illustrating matrix noncommutativity (\(RS \ne SR\) for that pair). It also shows that uniform scaling and rotation about the origin commute.
- **Numerical verification:** A point is manually scaled and rotated, then the result is compared with NumPy's calculation. Automated checks cover identity cases such as scaling by 1, a full-turn rotation, reflecting twice, and zero shear.

The notebook also varies scale factors, rotation angles, and shear factors, plotting each experiment for comparison. It connects these matrix methods to 2D graphics applications such as games, animation, vector illustration, and computer-aided design. Its examples are limited to a single 2D polygon and transformations about the origin; depth, perspective, and translation are outside its scope.

## Requirements

Run the notebook in Jupyter with Python, NumPy, and Matplotlib installed. Run the cells from top to bottom to generate the plots and numerical checks.

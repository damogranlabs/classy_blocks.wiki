# Roadmap
A quick overview of plans for near and farther future.

## Features
### Core
 - **Edge grading** could produce meshes with smaller differences in cell size between blocks of different sizes; also helps reduce skewness in certain situations. There are two options, one where all blocks use edge grading by default and the other where only certain blocks are graded per-request. The former will produce blockMeshDicts that are less user-readable/editable but the latter will introduce messy code.
 - **Pip package** (and everything that goes with it). Ability to do *pip install* instead of wrestling with git submodules and whatnot.

### More shapes:
 - **T-joint, X-joint**: useful for studying pipe flow but I currently don't think there's a lot of interest in those simulations/meshes.
 - **Hemisphere** with given angle (a.k.a. cone cap) and **HemisphereWall**; same as the above regarding usefulness; HemisphereWall would be useful for studying flow around shapes of revolution. However, structured meshes can produce a ridiculously high number of cells very quickly - in this regard unstructured meshes can be much more economical with refinement options that are not possible here.
 - **Box with hole** for modelling heat exchangers or flow from a large vessel

### Chaining
 - `Box.chain(o:Box, direction:int, length:float) -> Box`; create another Box in given direction (0-x, 1-y, 2-z)
 - `Block.get_face(face:str) -> Face` extracts face from a block so that it can be used for new operations. Naming as defined in Block object
 - `Block.chain(o:Block, end:Face, edges:List) -> Block`: low-level chaining of blocks as a shortcut to `Block.get_face()`
 - `Shape.get_face(direction:str, i:int)`: for example `Cylinder.get_face('outer', 2)` would return the outer face opposite of specified radius_point. The string argument to get_face() should match names to other methods (set_outer_patch() etc).

### Convenience
 - **More debug options**. For a start, a connection between block and shape should be written to dict for easier location of failed blocks...
 - **Block.offset()** for easier creation of layouts with boundary layers that don't propagate into domain

### Badassness
 - **Blocking optimization**, workflow approximately as follows:
    1. Blocks are defined with *smart points* of different degrees of freedom; fixed (0 DoF), movable along curve (1 DoF), attached to surface (2 DoF) and free (3 DoF)
    1. Define block quality (similar to cell quality in checkMesh)
    1. Move smart points along their degrees of freedom to obtain highest possible block quality
 - **Smoothing**, more variants possible: 
    - With edge grading
    - Laplacian smoothing on block - could replace the above 'optimization algorithm', currently it works iteratively by choosing the point that defines the worst blocks and try to improve quality locally. Then moves on and repeats until quality keeps getting lower. Uses `scipy.optimize.minimize` as a workhorse
    - Laplacian smoothing after blockMesh is run, as a separate OpenFOAM application. This is a working attempt but needs some TLC: https://github.com/OpenEngineer/optiMesh. This has nothing to do with classy_blocks in particular but could be of great use to anyone in general. Also with such a tool on hand, precise blocking and cell counts would probably be much less important, thus saving the time on that kind of polishing.
 - **`refineWallLayer`** calculation. The inverted scenario where blockMesh would create a High-Re mesh and `refineWallLayer` would then create boundary layers. Cell size on wall would have to be calculated with regard to sum of added BL cells afterwards. The problem at the moment is that when projecting thin boundary layers to STL, high skewness and non-orthogonal faces/cells can be produced if STL is not fine enough. This would be a witty workaround, hopefully.
 
## Tutorials and documentation
 - **More examples** (any requests?)
 - **Documentation** in code, especially for keyword arguments for grading and cell count. Currently implemented as `**kwargs` a couple of layers higher so IDEs can't tell the options. Also everything else needs more proper docstrings.
 - **Documentation on web** readthedocs.io or similar but at the moment the above option together with examples should be enough IMO.

## Code Hygiene
 - **Type hinting**
 - **Structure of modules**; files are too long already but dividing them will make importing cumbersome. Should be resolvable with __init__ scripts
 - **More tests**, currently many features are untested, marked with `TODO: TEST`
 - **Move tests from examples to package**

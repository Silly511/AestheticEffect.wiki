The hologram projector allows you to create 3D holograms using a very basic coding language. In the GUI you can type in your code or import it from a file. You can also export code to a file to give to other people or use the same code in multiple different places. You can download a very basic script <a href="https://gist.githubusercontent.com/Silly511/a37084c2ad5413b831b088733d3501b3/raw/9e03d0ccf9992535b48afa6f5e9b8c322b1dbf66/demo.glcode">here</a>. Make sure to save it with a .glcode extension.

When broken it will retain the code inside the item.

## Code Syntax
Each line is a different command. Empty lines or lines that begin with `//` are ignored. You call commands using `<command>: <argument 1>, <argument 2>, <argument 3>, etc.` Replace `<command>` with the command you want and list the arguments after the colon in a comma separated list. Arguments are basically what options you want the command to execute with.

For example, to set the color of all shapes drawn after the command to blue you would use `color: #0000FF`. `color` is the command, and `#0000FF` is an argument specifying what color you want in standard hex notation(if you don't don't know what that is or how to use it look at <a href="https://www.w3schools.com/colors/colors_hexadecimal.asp">this</a>). The `color` command also has another optional argument that allows you to set transparency that comes after the color argument. So `color: #00FF00, 0.5` will set the color of all shapes drawn after it to green with half transparency.

#### Drawing Shapes
To actually create shapes that appear in the world we have to enter drawing mode. To enter drawing mode use `==<draw mode>==`. Replace `<draw mode>` with the mode you want to draw in. Some basic draw modes are:
* __quad__: Allows you to draw polygons with four sides.
* __triangle__: Allows you to draw triangles of any type.
* __line__: Allows you to draw lines between two points. Line width can be set by calling the command `lineWidth: <width>` before starting draw mode. The default width is two.

Once in draw mode you can call the command `addVertex: <x>, <y>, <z>, <optional color>` to add a vertex(corner of a shape) at a specific point. If you don't use the `<color>` argument then the vertex will use the color specified by the `color` command.

Once you're done adding vertexes then use `====` to exit draw mode. If you don't exit draw mode then what you drew won't appear in the world.

#### Command List
List of all commands and what they do.

* `translate: <x>, <y>, <z>`: Adds an offset to every shape drawn after it. Note for people who are used to how Open GL uses translate, this _adds_ to the translation, not sets it. This is to make up for the fact that you can't push or pop matrixes.
* `resetTranslate`: Resets the translation back to zero.
* `lineWidth: <width>`: Sets the width of all lines rendered after it. Default is two.
* `color: <color>, <optional transparency>`: Sets the default color for all vertexes drawn after it. `<color>` is in hex notation beginning with a hashtag, and `<transparency>` is a floating point from one to zero. If `<transparency>` is excluded it will default to 1.0.
* `rotate: <angle>, <axis>`: Rotates everything rendered after it by `<angle>`. `<axis>` is can one to three letters long and each letter will specifiy an axis to rotate around. So using `x` as the axis will rotate around the X axis. Using `xy` will rotate around the X and Y axes. etc.
* `addVertex: <x>, <y>, <z>, <optional color>`: Adds a vertex at `<x> <y> <z>`. `<color>` is optional, if excluded it will use the color specified by the `color` command. Can only be used while in draw mode.
* `addQuad: <x>, <y>, <z>, <size>, <optional color>`: Helper command that adds a quad at `<x> <y> <z>` with `<size>`. If specified, `<color>` is used as the color. This is the same as using `addVertex` to add the individual vertexes but is meant to make create simple shapes require less commands. Can only be used when drawing quads.
* `addTriangle: <x>, <y>, <z>, <size>, <optional color>`: Same thing as `addQuad` except adds a triangle.

More commands will be added soon. Remember this mod is in early beta and is very content lacking. I hope to allow access to almost every OpenGL command once this mod is fully released.

## Crafting
<img src="http://minecraftrecipedesigner.com/creations/210577.png">
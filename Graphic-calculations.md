# Table of content

1. [Shader](#shader)
    1. [Fragment shader](#fragment-shader)
        - [Face normal of a triangle](#face-normal-of-a-triangle)

<br><br>

# Shader

## Fragment Shader
### Face normal of a triangle 

From [this](https://www.opengl.org/discussion_boards/showthread.php/200845-How-to-best-deal-with-colors-and-normals?p=1291981#post1291981) thread:

~~~ GLSL
N = cross(dFdx(p), dFdy(p))
~~~

`p` is the fragment position in any affine space (object space, world space or eye space, but not NDC). The normal `N` will be in the same space.
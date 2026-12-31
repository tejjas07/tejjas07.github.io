## MTLX 
MaterialX is a common language for describing materials and different programs and renderers can read it.
In Houdini it's node starts with `mtlx`

> Karma reads the `mtlx` language
> Arnold can also read this language

### Material Library 
`stage node` that puts material in USD scene.  


### the process
`mtlx` the language
`karma material builder` language in nodes
`karma` the renderer who reads the language and draws the picture

## Write it now
Now let's write the language with nodes

### Material Requirements
1. Diffuse or Color
2. Roughness
3. Normal
   > Extras: Displacement, Opacity or Alpha


`Diffuse:` the basic color of the surface without shine or reflection. > `in MTLXimage` the `signature` will be color, the color space should be sRGB for a JPG or PNG.. 

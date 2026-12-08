## getting started

```python
import wgpu
from rendercanvas.auto import RenderCanvas, loop
```
> `import wgpu` loads the WebGPU API, the menu of functions.
> `RenderCanvas` is the window you draw into
> `loop` keeps that window alive and calls your drawing code over and over.
> `.auto` part means it picks a window system for you, so you don't have to.


## methods 

### `request_adapter_sync()` 

 `request_adapter_sync()` is a method on wgpu.gpu (the entry point object). it has three parts the library, the entry point and the method.




### getting info from the graphic card and syncing

```python
adapter = wgpu.gpu.request_adapter_sync() #get the info about the gpu
device = adapter.request_device_sync() #from the gpu i found, open a working connection and call it as device
```
sync: synchronous, wait for the answer before moving forward! so until the info about the GPU arrives wait here and then move. 

> adapter name meaning: one particular GPU
> device is the link between your program and the GPU, (program is the python code, when you run your code python starts the script as program, and that program opens a connection to the GPU)

`wgpu.gpu` it's an object that lives inside the `wgpu` module, and the docs call it the entry point to the whole API. (ready made object but `hou.pwd()` is a function

`request_adapter_sync()` `request` means you are asking the system for something it may need a moment to find. `sync` is for synchronous not <u>syncing the GPU</u>

`request_device_sync()` `device` is the open connection to the card, and it's what it will use to create things.

### canvas
```python
canvas = RenderCanvas(size=(640,480), title = "string")
```
> RenderCanvas class syntex
RenderCanvas(size,title) # size = (x,y), "title"

```python
context = canvas.get_wgpu_context()
```
> asks the window for it's context, which is the part of the window the GPU is allowed to draw onto. the context is the connection between the window you see and the WebGPU.

```python
render_texture_format = context.get_prefered_format(device.adapter)
print(render_texture_format)
```
why the format is asked from the window not the GPU? and why this method on the context? 
>> GPU can store pictures in many formats, but only some of them can be shown in a given window by your operating system. so the question is now what can this window show? and the window is the one that knows. Context is the shown part of the window, where there will be pictures so ask context what you can show? which format are you compatible with?


render_texutre_format will give you `bgra8unorm-srgb`
> bgra is blue,green,red,alpha
> 8 is bits per channel so 0 to 255
> unorm is normalized, 0 to 255 to 0 to 1.
> srgb, GPU will convert colors to srgb curve

asks which pixel format this window likes, "window already knows which format suits it, ask and save it in a variable `render_texture_format`"
`device.adapter` is the attribute of the device

### connect window to GPU
we need to connect the window to the GPU so GPU is allowed to draw onto it

```python
context.configure(device = device, format = render_texture_format)
```
> we need device, the working connection of the program with the GPU and what is the format.

`context` part of the window that GPU will see
`.configure` is a method on that context. it means "set yourself up for drawing with these settings"
`device = device` which GPU connection will draw here
`format = render_texture_format` pixel format suitable for the drawing



## Shader
A shader is a small program that runs on the GPU and it decides where things go and what color they are,(instructions). GPU runs it many times at once, and each run handles one small piece of picture. 

> vertex shader: <u>a corner of a triangle</u> Decide where that vertex lands on screen
> fragment shader: <u>pixels inside the triangle</u> decide that pixel's color


```python
shader = device.create_shader_module(code = wgsl_shader_source)

```
wgsl is the webGPU shading language, a small language built for running on pixles at once. python can't run it that's why the shader sit's inside a text string, and python only carries it. 
`wgsl_shader_source` 




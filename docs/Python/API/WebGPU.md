## getting started

```python
import wgpu
from rendercanvas.auto import RenderCanvas, loop
```
> `import wgpu` loads the WebGPU API, the menu of functions.
> `RenderCanvas` is the window you draw into
> `loop` keeps that window alive and calls your drawing code over and over.
> `.auto` part means it picks a window system for you, so you don't have to.


### getting info from the graphic card and syncing

```python
adapter = wgpu.gpu.request_adapter_sync() #get the info about the gpu
device = adapter.request_device_sync() #from the gpu i found, open a working connection and call it as device
```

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
render_texture_format = context.get_preffered_format(device.adapter)
print(render_texture_format)
```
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
`context` part of the window that GPU will see
`.configure` is a method on that context. it means "set yourself up for drawing with these settings"
`device = device` which GPU connection will draw here
`format = render_texture_format` pixel format suitable for the drawing


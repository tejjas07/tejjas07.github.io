## CHECK downloded API's

go to project.toml and check dependencies
> this is where you would find your downloaded API's, and it will be exclusive to your project not for the whole python library.


## CLONE




## CHECK WGPU (working or not)
```python
import wgpu #(import wgpu first)

adapter = wgpu.gpu.request_adapter_sync(power_preference="high-performance")
print(adapter.info)
```
this will give you the details of the graphic card in the machine.

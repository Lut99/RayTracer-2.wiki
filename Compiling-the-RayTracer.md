On this page, we will discuss how to compile the RayTracer in detail. For a quick usage overview, see the [Quickstart Guide](Quickstart-Guide).

## Compiling the standard RayTracer
To compile the RayTracer as standard, simply run:  
```make raytracer```  
to compile it with the default rendering backend (sequential). Make will automatically handle creating folders if they are not already there. Note that, if the RayTracer has been compiled before, the usage of ```make clean``` is strongly recommended to always force linking for different rendering backends (see next section). This can be done with a single command:  
```make clean && make raytracer```

## Choosing the rendering backend
The compiler supports several renderers, optimised in different ways (see the [Renderers](Renderers) page). To compile the RayTracer with one of those renderers, add the following argument to the command:  
```RENDERER=[seq|cpu|cuda]```  
The appropriate renderer will then be compiled and linked to the executable. If this is not given, the default, sequential renderer is used.

An example using a custom rendering backend:  
```make clean && make raytracer RENDERER=cpu```

## Debugging
To add debug symbols, add the following argument to the make command:  
```DEBUG=1```  
For example, to debug a raytracer with a CUDA backend and debug symbols:  
```make clean && make raytracer RENDERER=gpu DEBUG=1```  
Note that, of course, ```DEBUG``` can be added independently of ```RENDERER```, and that the order of the two does not matter.
# Paths

The Direct2D renderer supports GPU-accelerated rendering of JUCE Path objects. When you call Graphics::fillPath or Graphics::strokePath, the renderer converts the Path to Direct2D Geometry and renders the Geometry. No code changes are necessary.

## Path performance

A Direct2D Geometry is really just a list of drawing commands, much like a JUCE Path. 
To render a geometry, the geometry must first be converted to vertex data through a process called tessellation, then rasterize the vertex data. Some of this conversion is done in software and cannot benefit from hardware acceleration. Creating and painting a complex Geometry can therefore still use significant CPU time. 

You can improve path drawing performance by caching the path object in the GPU, or by rendering the Path to an Image.

### Path caching

The Direct2D can cache Paths in the GPU as geometry realizations. A geometry realization is a Geometry that has been tessellated but not yet rasterized. A geometry realization take longer to create than a geometry but are significantly faster to draw than a geometry.

See here for more information:
https://learn.microsoft.com/en-us/windows/win32/direct2d/geometry-realizations-overview

Geometry realizations are not suitable for every geometry. A Path created in a paint handler as a temporary stack variable should to be cached. Cached geometry realizations are best suited for more complex Path objects that will be reused. 

The renderer will cache Path objects as geometry realizations if fillPath or strokePath is called twice for the same unmodified Path. If you have a Path object that you use more than once (such as a logo, icon, or background graphic), consider storing that Path as a member variable of your Component or elsewhere on the heap. 

In some cases, you have the Path as a member variable but you don't want the path to be cached because the path will be changing frequently enough that you don't want to incur the cost of creating the geometry realization. The renderer will not cache a modified path, so to prevent the path being cached you can do one of the following:

* Modify the path in some way, such as calling path.setNonZeroWinding(path.getNonZeroWinding());
* Copy the path to a temporary variable and draw the temporary path instead

Note that geometry realizations can take several seconds to create if the Path has many thousands of points. 

Drawing filled geometry realizations is slower than drawing bitmaps, and drawing stroked geometry realizations is slower than drawing filled geometry realizations. '

Path caching is still under review by the JUCE team and may change in the future.

### Rendering a Path to an Image

Pre-rendering a Path to an Image is much faster than drawing or stroking a path, even if the path is cached. This will, of course, use more VRAM and will not scale as nicely.

For a demonstration of drawing thousands of images or paths, please see the "Particles" PIP in this repository.
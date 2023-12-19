# Paths

The Direct2D renderer supports GPU-accelerated rendering of JUCE Path objects. When you call Graphics::fillPath or Graphics::strokePath, the renderer converts the Path to Direct2D Geometry and renders the Geometry. No code changes are necessary.

## Path caching

The Direct2D can cache Paths in the GPU as geometry realizations. A geometry realization is a geometry that has been tesselated but not rasterized.




## Geometry creation time


The beta JUCE Direct2D renderer provides GPU-accelerated rendering using the standard JUCE Graphics API. Direct2D mode is enabled by default on the beta branch, and existing code should just work with no changes.

Direct2D can yield vastly improved performance over the existing software renderer, but please bear in mind you may well need to modify your code and iterate until you find the best approach. This wiki outlines a few methods you can use to use the renderer and your GPU more efficiently. 

## Direct2D debug layer

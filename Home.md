The beta JUCE Direct2D renderer provides GPU-accelerated rendering using the standard JUCE Graphics API. Direct2D mode is enabled by default on the beta branch, and existing code should just work with no changes.

That being said, there are methods to use the renderer and your GPU more efficiently. Direct2D resources are relatively expensive to create and fast to draw, so in general you want to structure your code to reuse Image and Path objects as much as possible. In practice, this means keeping Image and Path objects as member variables in your Component classes, or using some other means of retention such as the JUCE ImageCache.

Direct2D can yield vastly improved performance over the existing software renderer, but please bear in mind you may well need to modify your code and iterate until you find the best approach. This wiki outlines a few methods you can use to retain and reuse resources for the best results.

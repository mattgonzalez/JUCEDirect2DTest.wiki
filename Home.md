The beta JUCE Direct2D renderer provides GPU-accelerated rendering using the standard JUCE Graphics API. Direct2D mode is enabled by default on the beta branch, and existing code should just work with no changes.

Direct2D can yield significantly improved performance over the existing software renderer, but please bear in mind you may well need to modify your code and iterate until you find the best approach. This wiki outlines a few methods for using the renderer and your GPU more efficiently.

Please note that JUCE Direct2D support is still under review by the JUCE team and may change in the future.

## Direct2D debug layer

The renderer enables the Windows Direct2D debug layer if JUCE_DEBUG is set. The Direct2D debug layer is an optional Windows feature that writes error messages and warnings to the debugger output. You can find more information here, including how to install the debug layer:

https://learn.microsoft.com/en-us/windows/win32/direct2d/direct2ddebuglayer-portal

Normally you should not need the debug layer, but it may prove useful for the beta test.

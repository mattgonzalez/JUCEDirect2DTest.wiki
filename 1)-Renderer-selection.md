Direct2D mode is enabled by default for all windows and images. The software renderer is still available. 

You can set the renderer for a specific window by calling [ComponentPeer::setCurrentRenderingEngine](https://docs.juce.com/master/classComponentPeer.html#a44614a1572c6c8860821f3ab5db12ea5). Component peers are usually created when a component is added to the desktop, so it's generally safe to access the component peer in the constructor for your ResizableWindow or DocumentWindow-derived class.

``` 
    void setDirect2DEnabled(juce::Component* component, bool direct2DEnabled)
    {
        if (auto peer = component->getPeer())
        {
            peer->setCurrentRenderingEngine(direct2DEnabled ? 1 : 0);
        }
    }

    class MainWindow    : public juce::DocumentWindow
    {
    public:
        MainWindow (...)
            : DocumentWindow (...)
        {
            //
            // Usual window setup code
            //

            //
            // Set this window to software mode
            //
            setDirect2DEnabled(this, false);
```            
You can override parentHierarchyChanged in your child component to be notified when the peer is created and it's safe to change the renderer:

```
    void ChildComponent::parentHierarchyChanged() override
    {
        if (auto peer = component->getPeer())
        {
            peer->setCurrentRenderingEngine(0); // 0 for software mode, 1 for Direct2D mode
        }
    }
```

Of course, you can change the renderer at any time after the peer is created. Please refer to the "Select Renderer" example PIP in this repository.

Note that Direct2D mode may still be enabled for other windows, such as dropdown menus or drop shadows.
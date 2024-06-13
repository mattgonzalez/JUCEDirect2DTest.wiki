# Images

The JUCE Direct2D renderer stores Image bitmap data in the GPU by default. No code changes are needed; the renderer includes a Direct2D implementation of NativeImageType, so just create and paint your Image as you normally would.

```
class ImageDrawTest : public Component
{
    juce::Image cachedImage;
    juce::Rectangle<int> imagePaintArea;

    void createCachedImage()
    {
        imagePaintArea = getLocalBounds().reduced(100);

        cachedImage = juce::Image{ juce::Image::ARGB, imagePaintArea.getWidth(), imagePaintArea.getHeight(), true };

        {
            //
            // For DirectD images, drawing doesn't actually happen until the Graphics object goes
            // out of scope. So - surround the Graphics object with braces.
            //
            Graphics g{ cachedImage };

            g.fillCheckerBoard(cachedImage.getBounds().toFloat(),
                cachedImage.getWidth() * 0.1f, cachedImage.getHeight() * 0.1f,
                Colours::lightgrey.withAlpha(0.5f), Colours::darkgrey.withAlpha(0.5f));
        }
    }
};
```

Note that the Image will not actually be painted until the Graphics object goes out of scope; this is specific to how Direct2D works. 

Please refer to the Image Draw Test PIP in this repository for a more detailed example.

## Performance

In general, Direct2D resources are more expensive to create than they are to draw. If you have an Image you intend to paint more than once, keep it as a member variable in your class, or in the JUCE ImageCache. As long as the Image object's internal store exists, the bitmap data will exist in VRAM in the GPU and can be painted very quickly. Avoid creating a new Image on the stack in your paint handler; doing so will reduce performance.

Please refer to the Particles PIP in this repository for an example of reusing an Image.

# Images

The JUCE Direct2D renderer stores Image bitmap data in the GPU by default. No code changes are needed; the renderer includes a Direct2D implementation of NativeImageType, so just create and paint your Image as you normally would.

class ImageDrawTest : public juce::Component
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
            juce::Graphics g{ cachedImage };

            g.fillCheckerBoard(cachedImage.getBounds().toFloat(),
                cachedImage.getWidth() * 0.1f, cachedImage.getHeight() * 0.1f,
                Colours::lightgrey.withAlpha(0.5f), Colours::darkgrey.withAlpha(0.5f));
        }
    }
};

Note that the Image will not actually be painted until the Graphics object goes out of scope; this is specific to how Direct2D works. 

## GPU image caching



## Handle adapter removal

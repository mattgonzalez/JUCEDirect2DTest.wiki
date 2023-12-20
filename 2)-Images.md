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

## DPI scaling

Unlike standard JUCE Images, Direct2D bitmaps have an intrinsic DPI scale property. If you are painting an Image onto a window, the DPI scale for that Image should match the DPI scale for that window. If the DPI scale of the Image doesn't match the window DPI scale, the image will be resampled, reducing visual fidelity.

For now, you can create DPI-scaled Image objects by using the alternate constructor for NativeImageType:

```
NativeImageType nativeImageType{ (float) getPeer()->getPlatformScaleFactor() };
auto image = juce::Image{ nativeImageType.create(juce::Image::ARGB, imagePaintArea.getWidth(), imagePaintArea.getHeight(), true) };
```
The renderer will create a DPI-scaled bitmap in the GPU; any painting to the Image will be automatically scaled and rendered at the higher DPI. The dimensions of the Image will be in logical pixels (also known as points, or device-independent pixels); the GPU bitmap will be stored as physical pixels and will be larger than the size set in the Image.

If you access the bitmap data using Image::BitmapData, that bitmap data will be provided as physical pixels. For example, if you create a 100 x 100 point image and set the DPI scale to 125%, the BitmapData will be 125 physical pixels wide and 125 physical pixels high.

Please note that image DPI scaling is still under review by the JUCE team and that this may change in the future.

## Graphics adapter unexpected removal

The GPU may become temporarily unavailable under certain circumstances, such as changing the DPI scaling or updating your graphics driver. Should the GPU unexpectedly vanish, the Image data stored in the GPU will no longer be available and will need to be recreated.

You can detect that your Image data has been deleted by attaching a listener to the ImagePixelData for your Image and implementing imageDataBeingDeleted(). Be aware that the GPU may not yet be available during this callback, so you will need to defer recreating your image using an AsyncUpdater or other callback.

You can also call Image::isNull() or Image::isValid(); if the Image is not valid it will need to be recreated.

You can test handling adapter removal by changing the DPI setting for your display, or by using Microsoft's "dxcap" tool:
https://learn.microsoft.com/en-us/windows/uwp/gaming/handling-device-lost-scenarios

Please note that handling adapter removal is still under review by the JUCE team and that this may change in the future.
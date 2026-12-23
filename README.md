# image-editor

A small Paint-like image editor for Windows, written in C# with Windows Forms. It opens a JPG or PNG, applies colour filters, draws shapes and saves the result.

University project from my informatics engineering studies, uploaded in January 2024. It is kept here as an archive and is not maintained.

## What it does

- **Open and save** JPG and PNG files (File menu or toolbar).
- **Undo and redo** with two bitmap stacks.
- **Two ways to process pixels**, to compare their speed:
  - **Fast** menu: copies the whole bitmap into a byte array with `LockBits` and `Marshal.Copy`, changes the bytes, and writes them back.
  - **Slow** menu: the same kind of filters with `GetPixel` / `SetPixel` on every pixel.
- **Filters**: three greyscale methods (average, (max + min) / 2, and a luminance formula), darker and lighter by a percentage you type in, and keeping only the red, green or blue channel.
- **Merge**: blends the image with a colour you pick, or with a second image, using a ratio in percent.
- **Rotate**: rotates the image by 60 degrees and scales it to half size on a black background.
- **Shapes**: drag with the mouse to draw a rectangle (in the colour you choose) or an ellipse.

There is no crop tool, although the earlier version of this README listed one.

## How to build

1. Open `WindowsFormsApplication1.sln` in Visual Studio (any version with the .NET desktop workload).
2. The project targets .NET Framework 4.6.1; install that targeting pack if Visual Studio asks for it.
3. Build and run (F5). There are no external packages.

## Known limits

- The project still has Visual Studio's default name, `WindowsFormsApplication1`.
- All editing logic lives in the form's event handlers (`Form1.cs`); only shape drawing is in a separate `ImageEditor` class.
- The "fast" filters assume 4 bytes per pixel, most slow filters and the rotation do not add an undo step, the image merge uses the second image's red channel for all three colours, and the ellipse is always green.

## What I would do differently today

- Move every filter into its own class behind one interface, with unit tests on small bitmaps, and keep the form for input and display only.
- Handle pixel formats explicitly and run long filters off the UI thread.

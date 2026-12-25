# Image Filters

A menu-driven C++ console application for loading an image, applying filters to it and saving the result.

## Features

- Grayscale, black and white, and invert
- Merge two images
- Flip and rotate (90, 180, 270 degrees)
- Lighten and darken
- Crop and resize (by ratio or by dimensions)
- Simple and fancy frames
- Edge detection (Sobel operator)
- Gaussian blur
- Purple, red and sunlight color effects

## Build and Run

Requires CMake 3.27 or later and a compiler with C++23 support. The app was written with Windows in mind: opening the saved image uses a Windows command.

```bash
cmake -S . -B build
cmake --build build
```

Run the `ImageFilters` executable from the `build` folder, then enter the path of an image (`.png`, `.jpg`, `.jpeg` or `.bmp`, in lowercase).

## Credits

- `Image_Class.h`: course image library from FCAI, Cairo University (authors listed in the file)
- [stb_image and stb_image_write](https://github.com/nothings/stb) by Sean Barrett and contributors

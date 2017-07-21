## Table of Contents

- **[Functions](#functions)**
    - [get_image()](#get_imageimage-cache_dir)


## Functions

### `get_image(image, cache_dir)`

**Parameters:**

- **`image`**: 
    - A path to an image or a directory.
    - When a directory is passed `wal` will select a random image from the directory.
- **`cache_dir`**: 
    - This is optional, only set it if you'd like to use a different cache location.

**Returns:**

This function validates image input and returns a `Path` object.
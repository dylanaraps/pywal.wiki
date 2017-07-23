## Table of Contents

- **[Functions](#functions)**
    - [pywal.get_image()](#pywalget_imageimg-cache_dir)
    - [pywal.create_pallette()](#pywalcreate_paletteimg-cache_dir-color_count-quiet)
    - [pywal.send_sequences()](#pywalsend_sequencescolors-vte-cache_dir)
    - [pywal.reload_env()](#pywalreload_envcache_dir)
    - [pywal.export_all()](#pywalexport_allcolors-cache_dir)
    - [pywal.export()](#pywalexportcolors-file-cache_dir)
    - [pywal.set_wallpaper()](#pywalset_wallpaperimg)
    - [pywal.reload_colors()](#pywalreload_colorsvte-cache_dir)
- **[Examples](#examples)**
    - [Simple Example](#simple-example)
    - [More Complex Example (Custom cache location)](#more-complex-example-using-custom-cache-location)


## Functions


### `pywal.get_image(img, cache_dir)`

**Parameters:**

- **`image`**: 
    - Optional: `False`
    - Type: `string`
    - A path to an image or a directory.
    - When a directory is passed `wal` will select a random image from the directory.
- **`cache_dir`**: 
    - Optional: `True`
    - Type: `Path`
    - Default: `~/.cache/wal`
    - Only set this if you'd like to use a different cache location.

**Returns:**

This function validates image input and returns a string containing the full path to the image.


### `pywal.create_palette(img, cache_dir, color_count, notify)`

**Parameters:**

- **`image`**: 
    - Optional: `False`
    - Type: `string`
    - A path to an image or a directory.
- **`cache_dir`**: 
    - Optional: `True`
    - Type: `Path`
    - Default: `~/.cache/wal`
    - Only set this if you'd like to use a different cache location.
- **`color_count`**:
    - Optional: `True`
    - Type: `integer`
    - Default: `16`
    - How many colors to return.
- **`notify`**:
    - Optional: `True`
    - Type: `boolean`
    - Default: `False`
    - Whether or not to display notifications.

**Returns:**

This function generates a colorscheme using `imagemagick` and returns a `dict` containing the colors.


### `pywal.send_sequences(colors, vte, cache_dir)`

**Parameters:**

- **`colors`**: 
    - Optional: `False`
    - Type: `dict`
    - Example: The output of `wal.create_palette()`
- **`vte`**:
    - Optional: `False`
    - Type: `boolean`
    - Set this to `True` if you're using a VTE based terminal.
        - xfce4-terminal, termite, gnome-terminal etc.
- **`cache_dir`**: 
    - Optional: `True`
    - Type: `Path`
    - Default: `~/.cache/wal`
    - Only set this if you'd like to use a different cache location.

**Returns:**

N/A

**Purpose:**

This function uses a `dict` of colors to apply the colorscheme to every open terminal emulator.


### `pywal.reload_env(cache_dir)`

**Parameters:**

- **`cache_dir`**: 
    - Optional: `True`
    - Type: `Path`
    - Default: `~/.cache/wal`
    - Only set this if you'd like to use a different cache location.

**Returns:**

N/A

**Purpose:**

This function reloads various programs and imports the colors into the `xrdb`.


### `pywal.export_all(colors, cache_dir)`

**Parameters:**

- **`colors`**: 
    - Optional: `False`
    - Type: `dict`
    - Example: The output of `wal.create_palette()`
- **`cache_dir`**: 
    - Optional: `True`
    - Type: `Path`
    - Default: `~/.cache/wal`
    - Only set it if you'd like to use a different cache location.

**Returns:**

N/A

**Purpose:**

This function takes template files from a directory, substitutes the markers and exports the file to the `cache_dir`.


### `pywal.export(colors, file, cache_dir)`

**Parameters:**

- **`colors`**: 
    - Optional: `False`
    - Type: `dict`
    - Example: The output of `wal.create_palette()`
- **`file`**: 
    - Optional: `False`
    - Type: `string`
    - Values: `colors.css`, `colors-konsole.colorscheme`, `colors.scss`, `colors.Xresources`, `colors.json`, `colors-putty.reg`, `colors.sh`
    - Which template file to export.
    - Example: `pywal.export(colors, "colors.css")`
- **`cache_dir`**: 
    - Optional: `True`
    - Type: `Path`
    - Default: `~/.cache/wal`
    - Only set it if you'd like to use a different cache location.

**Returns:**

N/A

**Purpose:**

This function exports the colors in the specified format.

**Note:**

If you'd like to export in all formats use `pywal.export_all()`.


### `pywal.set_wallpaper(image)`

**Parameters:**

- **`image`**: 
    - Optional: `False`
    - Type: `string`
    - A path to an image or a directory.

**Returns:**

N/A

**Purpose:**

This function takes an image as input and sets the wallpaper.


### `pywal.reload_colors(vte, cache_dir)`

**Parameters:**

- **`vte`**:
    - Optional: `False`
    - Type: `boolean`
    - Set this to `True` if you're using a VTE based terminal.
        - xfce4-terminal, termite, gnome-terminal etc.
- **`cache_dir`**: 
    - Optional: `True`
    - Type: `Path`
    - Default: `~/.cache/wal`
    - Only set this if you'd like to use a different cache location.

**Returns:**

N/A

**Purpose:**

This function reapplies the colorscheme to the terminal. Same as `wal -r`.


## Examples


### Simple example.


```py
"""Simple script for wal api."""
import pywal


def main():
    """Main function."""
    # Validate image and pick a random image if a
    # directory is given below.
    image = pywal.image.get("/home/dylan/Pictures/Wallpapers/")

    # Return a dict with the palette.
    # Set quiet to 'True' to disable notifications.
    colors = pywal.colors.get(image)

    # Apply the palette to all open terminals.
    # Second argument is a boolean for VTE terminals.
    # Set it to true if the terminal you're using is
    # VTE based. (xfce4-terminal, termite, gnome-terminal.)
    pywal.sequences.send(colors, vte=False)

    # Export all template files.
    pywal.export.every(colors, cache_dir)

    # Export individual template files.
    pywal.export.color(colors, "xresources", "/home/dylan/.Xresources")
    pywal.export.color(colors, "shell", "/home/dylan/colors.sh")

    # Reload xrdb, i3 and polybar.
    pywal.reload.env()

    # Reload individual programs.
    pywal.reload.i3()
    pywal.reload.polybar()

    # Set the wallpaper.
    pywal.wallpaper.change(image)


main()
```


### More complex example (Using custom cache location).


```py
"""Test script for wal api.
   This script uses a custom cache location for the files."""
import pathlib
import pywal


CACHE_DIR = pathlib.Path.home() / "wal-test"
COLOR_COUNT = 16


def main():
    """Main function."""
    # Validate image and pick a random image if a
    # directory is given below.
    #
    # CACHE_DIR is an optional argument and is used to check the current
    # wallpaper against the random selection. This prevents shuffling to
    # the identical image when a directory is passed as an argument.
    image = pywal.image.get("/home/dylan/Pictures/Wallpapers/", CACHE_DIR)

    # Return a dict with the palette.
    #
    # The last argument is 'quiet' mode. When set to true, no notifications
    # are displayed.
    colors = pywal.colors.get(image, CACHE_DIR, COLOR_COUNT)

    # Apply the palette to all open terminals.
    # Second argument is a boolean for VTE terminals.
    # Set it to true if the terminal you're using is
    # VTE based. (xfce4-terminal, termite, gnome-terminal.)
    pywal.sequences.send(colors, False, CACHE_DIR)

    # Export all template files.
    pywal.export.every(colors, CACHE_DIR)

    # Export individual template files.
    pywal.export.color(colors, "colors.Xresources", CACHE_DIR)
    pywal.export.color(colors, "colors.sh", CACHE_DIR)

    # Reload xrdb, i3 and polybar.
    pywal.reload.env(CACHE_DIR)

    # Reload individual programs.
    pywal.reload.i3()
    pywal.reload.polybar()

    # Set the wallpaper.
    pywal.wallpaper.change(image)


main()
```
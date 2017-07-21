## Table of Contents

- **[Functions](#functions)**
    - [wal.get_image()](#walget_imageimage-cache_dir)
    - [wal.create_pallette()](#walcreate_paletteimage-cache_dir-color_count-quiet)
    - [wal.send_sequences()](#walsend_sequencescolors-vte-cache_dir)
    - [wal.reload_env()](#walreload_envcache_dir)
    - [wal.export_all_templates()](#walexport_all_templatescolors-cache_dir-template_dir)
    - [wal.set_wallpaper()](#walset_wallpaperimage)
    - [wal.reload_colors()](#walreload_colorsvte-cache_dir)


## Functions


### `wal.get_image(image, cache_dir)`

**Parameters:**

- **`image`**: 
    - Optional: `False`
    - Type: `Path`
    - A path to an image or a directory.
    - When a directory is passed `wal` will select a random image from the directory.
- **`cache_dir`**: 
    - Optional: `True`
    - Type: `Path`
    - Default: `~/.cache/wal`
    - Only set it if you'd like to use a different cache location.

**Returns:**

This function validates image input and returns a `Path` object.


### `wal.create_palette(image, cache_dir, color_count, quiet)`

**Parameters:**

- **`image`**: 
    - Optional: `False`
    - Type: `Path`
    - A `Path` object pointing to a valid image.
    - Example: The output of `wal.get_image()`
- **`cache_dir`**: 
    - Optional: `True`
    - Type: `Path`
    - Default: `~/.cache/wal`
    - Only set it if you'd like to use a different cache location.
- **`color_count`**:
    - Optional: `True`
    - Type: `integer`
    - Default: `16`
    - How many colors to return.
- **`quiet`**:
    - Optional: `True`
    - Type: `boolean`
    - Default: `False`
    - Whether or not to display notifications.

**Returns:**

This function generates a colorscheme using `imagemagick` and returns a `dict` containing the colors.


### `wal.send_sequences(colors, vte, cache_dir)`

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
    - Only set it if you'd like to use a different cache location.

**Returns:**

N/A

**Purpose:**

This function uses a `dict` of colors to apply the colorscheme to every open terminal emulator.


### `wal.reload_env(cache_dir)`

**Parameters:**

- **`cache_dir`**: 
    - Optional: `True`
    - Type: `Path`
    - Default: `~/.cache/wal`
    - Only set it if you'd like to use a different cache location.

**Returns:**

N/A

**Purpose:**

This function reloads various programs and imports the colors into the `xrdb`.


### `wal.export_all_templates(colors, cache_dir, template_dir)`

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
- **`template_dir`**: 
    - Optional: `True`
    - Type: `Path`
    - Default: `Uses files included in pywal`
    - Only set it if you'd like to source templates from a different directory.

**Returns:**

N/A

**Purpose:**

This function takes template files from a directory, substitutes the markers and exports the file to the `cache_dir`.


### `wal.set_wallpaper(image)`

**Parameters:**

- **`image`**: 
    - Optional: `False`
    - Type: `Path`
    - A `Path` object pointing to a valid image.
    - Example: The output of `wal.get_image()`

**Returns:**

N/A

**Purpose:**

This function takes an image as input and sets the wallpaper.


### `wal.reload_colors(vte, cache_dir)`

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
    - Only set it if you'd like to use a different cache location.

**Returns:**

N/A

**Purpose:**

This function reapplies the colorscheme to the terminal. Same as `wal -r`.
## Core action hooks

### jeo_init

#### Description

This action is called after JEO has loaded. Useful for plugging new features for JEO.

#### Usage

```php
function my_jeo_plugin_init() {
  // Do something here
}
add_action('jeo_init', 'my_jeo_plugin_init');
```

### jeo_enqueue_scripts

#### Description

This action is called after JEO core scripts has been loaded.

#### Usage

function my_jeo_scripts() {
  wp_enqueue_script('jeo-dependent-script', get_stylesheet_directory_uri() . '/js/script.js');
}
add_action('jeo_enqueue_scripts', 'my_jeo_scripts');

## jeo_map_setup_options

## jeo_pre_get_map

# Embed action hooks

## jeo_before_embed

## jeo_after_embed

# Layers action hooks

## jeo_layer_save

# Markers action hooks

## jeo_markers_enqueue_scripts

## jeo_markers_before_print

## jeo_markers_after_print

## jeo_geocode_scripts

## jeo_geocode_box

## jeo_geocode_box_save
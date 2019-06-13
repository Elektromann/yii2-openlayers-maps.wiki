# Show simple map

This will show a map.

```php
<?= \elektromann\openlayers\Map::widget(); ?>
```

# Set map center position

You can use longitude and latitude (LonLat) coordinates to set position.

```php
<?= \elektromann\openlayers\Map::widget([
    'center' => [-0.1276474, 51.5073219], //London
]); ?>
```

Or you can use address to find coordinates by geocoding.

```php
<?= \elektromann\openlayers\Map::widget([
    'center' => "London",
]); ?>
```

# Show multi maps

To show multi maps echo more widgets.

```php
<?= \elektromann\openlayers\Map::widget([
    'center' => "London",
]); ?>
<?= \elektromann\openlayers\Map::widget([
    'center' => [13.3888599, 52.5170365], //Berlin
]); ?>
```
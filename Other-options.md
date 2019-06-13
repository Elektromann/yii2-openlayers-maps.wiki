# Box size

![Box size](https://github.com/Elektromann/informations-for-projects/blob/master/yii2-openlayers-maps/boxsize.png)

By default width is 100% and height is 500px. You can change it by "boxWidth" and "boxHeight" option.

```php
<?= \elektromann\openlayers\Map::widget([
    'center' => "London",
    'boxWidth' => "400px",
    'boxHeight' => "200px",
]); ?>
```

# Map id

It is create automatically but you can set your own map id.

```php
<?= \elektromann\openlayers\Map::widget([
    'center' => "London",
    'mapId' => "testmap",
]); ?>
```

# Full screen button

![Full screen button in the upper right corner](https://github.com/Elektromann/informations-for-projects/blob/master/yii2-openlayers-maps/fullscreen-button.png)

Allow a button to switch to full screen. You can see it in the upper right corner.

```php
<?= \elektromann\openlayers\Map::widget([
    'center' => "London",
    'fullScreenButton' => true,
]); ?>
```

# Zoom

![Zoom](https://github.com/Elektromann/informations-for-projects/blob/master/yii2-openlayers-maps/zoom.png)

By default zoom is 13.

```php
<?= \elektromann\openlayers\Map::widget([
    'center' => "London",
    'zoom' => 15,
]); ?>
```
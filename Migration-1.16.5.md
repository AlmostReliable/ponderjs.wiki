# `"ponder.registry"` Event
- For `event.create()` you only need to pass in the items the scene should be registered for.
- For `.scene()` you don't need to pass a default structure anymore, if you don't have one. Check [getting started](./1.-Getting-Started) for more information.

# For the scene builder

| Old version       | New version                             |
| ----------------- | --------------------------------------- |
| `scene.world()`   | `scene.world` or `scene.getWorld()`     |
| `scene.level()`   | `scene.level` or `scene.getLevel()`     |
| `scene.debug()`   | `scene.debug` or `scene.getDebug()`     |
| `scene.overlay()` | `scene.overlay` or `scene.getOverlay()` |
| `scene.effects()` | `scene.effects` or `scene.getEffects()` |
| `scene.special()` | `scene.special` or `scene.getSpecial()` |

## Shortcuts
### Showing a text
Old:
```js
scene
    .overlay()
    .showText(50)
    .colored(PonderPalette.GREEN)
    .text("This is an example text to show")
    .pointAt(util.vector().topOf(pos));
```
New:
```js
scene.text(50, "This is an example text to show", util.vector().topOf(pos)).colored(PonderPalette.GREEN);
```
### Showing controls
Old:
```js
scene.overlay().showControls(
    new PonderInput(pos, PonderPointing.LEFT)
        .rightClick()
        .withItem("shears"),
    120
);
```
New:
```js
scene.showControls(120, pos, "left").rightClick().withItem("shears");
```


## For the utils

| Old version     | New version                          |
| --------------- | ------------------------------------ |
| `util.grid()`   | `util.grid` or `utils.getGrid()`     |
| `util.select()` | `util.select` or `utils.getSelect()` |
| `util.vector()` | `util.vector` or `utils.getVector()` |



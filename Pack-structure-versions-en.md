# Pack structure versions

Pack functionality depends on the structure version, which is specified in `Settings.json` > `packStructureVersion` (more information [here](Pack-structure-en)).

The table below shows the list of changes for different pack structure versions

| Structure version  | TL alpha version (\<code>: \<name>) | TL release version (\<code>: \<name>) | Changes                                                                                                                                                                                                                                                                                    |
| ------------------ | ----------------------------------- | ------------------------------------- | ------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------ |
| 1                  |                                     | 10047: 1.11.8                         |                                                                                                                                                                                                                                                                                            |
| 2                  |                                     |                                       |                                                                                                                                                                                                                                                                                            |
| 3                  |                                     |                                       | Information (`.json`) for character file                                                                                                                                                                                                                                                   |
| 4                  |                                     |                                       | Translations support                                                                                                                                                                                                                                                                       |
| 5                  |                                     |                                       | Animated items and NPCs                                                                                                                                                                                                                                                                    |
| 6                  |                                     |                                       | Toggle animation of elements in GUI (`animate_in_gui` field in texture information)                                                                                                                                                                                                        |
| 7                  |                                     |                                       | 1. Predefined tags<br>2. Added predefined tag `Animated`                                                                                                                                                                                                                                   |
| 8                  |                                     |                                       | 1. Animated buffs<br>2. Removed `terrariaStructureVersion` field from `Settings.json`                                                                                                                                                                                                      |
| 9                  | 10052: 1.12.3                       | 10066: 1.23.4                         | ~~Bonus packs~~                                                                                                                                                                                                                                                                            |
| 10                 | 10061: 1.22.1                       | 10066: 1.23.4                         | Support for static WebP for icon, authors, and previews                                                                                                                                                                                                                                    |
| 11                 | 10071: 1.25                         | 10078: 1.28.3                         | Fonts                                                                                                                                                                                                                                                                                      |
| 12                 | 10072: 1.26                         | 10078: 1.28.3                         | Animated `Extra` textures                                                                                                                                                                                                                                                                  |
| 13                 | 10073: 1.27                         | 10078: 1.28.3                         | Audio                                                                                                                                                                                                                                                                                      |
| 14                 | 10075: 1.28                         | 10078: 1.28.3                         | Disable applying original texture size                                                                                                                                                                                                                                                     |
| 15                 | 10079: 1.29                         | 10084: 1.29.5                         | 1. Animation for `General` type textures (`0`)<br>2. Texture types `Item` (`1`), `Npc` (`2`), `Buff` (`3`) and `Extra` (`4`) marked as deprecated. New format uses horizontal position of animation frames<br>3. Added new texture type `Item` (`5`) with animation with horizontal frames |
| 16                 | 10080: 1.29.1                       | 10084: 1.29.5                         | 1. New author format (json)<br>2. Author icon height                                                                                                                                                                                                                                       |
| 17                 | 10086: 1.30                         |                                       | Additional predefined tags                                                                                                                                                                                                                                                                 |
| 17+ (no increment) | 11200: 1.40.30                      |                                       | Ability to mark mods as ignored when determining pack type (useful for adding mods for maps)                                                                                                                                                                                               |
| 18                 | 11211: 1.41.9                       | 11214: 1.41.12                        | Support for high-resolution animations (all frames must fit in a square of 8192 by 8192 pixels)                                                                                                                                                                                            |
| 19                 | 11215: 1.42                         | 11216: 1.42.1                         | Ability to mark translations as ignored when determining pack type                                                                                                                                                                                                                         |
| 20                 | 11217: 1.43                         |                                       | Support for structure properties in mods                                                                                                                                                                                                                                                   |
| 21                 | 11219: 1.44.1                       |                                       | 1. Support for Thread Static fields<br>2. Updated API for js mods: TL functions moved to `tl` property, except require and NativeClass                                                                                                                                                     |
| 22                 | 11239: 1.45.8                       | 11243: 1.45.12                        | Support for new Terraria version                                                                                                                                                                                                                                                           |
| 23                 | 11244: 1.46                         | 11254: 1.46.10                        | Support for new Terraria version 1.4.4.1                                                                                                                                                                                                                                                   |
| 24                 | 11257: 1.47                         | 11265: 1.47.8                         | Support for new Terraria version 1.4.4.9                                                                                                                                                                                                                                                   |
| 25                 | 11267: 1.48                         | 11267: 1.48                           | Support for new Terraria version 1.4.4.9.2                                                                                                                                                                                                                                                 |
| 26                 | 11277: 1.49.8                       | 11281: 1.49.12                        | Support for new Terraria version 1.4.4.9.5                                                                                                                                                                                                                                                 |
| 27                 | 11289: 1.52                         | 11294: 1.52.5                         | New methods in JavaScript API                                                                                                                                                                                                                                                              |
| 28                 | 11298: 1.53.0                       | 11305: 1.53.7                         | New methods in JavaScript API                                                                                                                                                                                                                                                              |
| 29                 | 11317: 1.56.0                       | 11318: 1.56.1                         | 1. Support for new Terraria version 1.4.4.9.8<br>2. Mods now throw an error when attempting to convert incorrect types to numbers                                                                                                                                                          |
| 30                 | 11319: 1.57.0                       | 11321: 1.57.2                         | Constructor methods in mods (`void .ctor(...)`) return `undefined`                                                                                                                                                                                                                         |
| 31                 | 11322: 1.58.0                       |                                       | Support for new Terraria version 1.4.5.4.2                                                                                                                                                                                                                                                 |
| 32                 | 11324: 1.58.2                       | 11325: 1.58.3                         | Support for new Terraria version 1.4.5.5.3                                                                                                                                                                                                                                                 |
| 33                 | 11328: 1.59.2                       | 11329: 1.59.3                         | Support for new Terraria version 1.4.5.6.4                                                                                                                                                                                                                                                 |
| 34                 | 11330: 1.60.0                       | 11333: 1.60.3                         | New methods in JavaScript API (`tl.cheatMenu.modControls`)                                                                                                                                                                                                                                 |
| 35                 | 11340: 1.64.0                       |                                       | New pack tags                                                                                                                                                                                                                                                                              |

## Migration

Different pack structure versions are not always compatible with each other. This means that migrating a pack to another structure version may require changing the pack's contents. TL Packer automatically performs migration for changes related to pack structure. However, other changes - for example, changes to logic in mods - may require manual content updates.

Below are the changes that need to be made when migrating from an earlier structure version to a newer one.

### From 29 to 30

In structure version 30, the return value from constructor methods in mods has been changed. Now constructors return nothing - previously they returned the object on which the constructor was called.

Example code:
```javascript
const Rectangle = new NativeClass('Microsoft.Xna.Framework', 'Rectangle');
const RectangleCtor = Rectangle['void .ctor(int x, int y, int width, int height)'];

const rectangleInstance = Rectangle.new();
const constructorResult = RectangleCtor(rectangleInstance, 1, 2, 3, 4);

tl.log(constructorResult.X);
```

In structure version 29, the log will output `1` - the value of the `x` parameter passed to the constructor, because `RectangleCtor` will return a copy of the `rectangleInstance` object.

In structure version 30, this code will fail with an error because JavaScript cannot read the value of `constructorResult.X`, since `constructorResult` will be `undefined`.

To make this code work in version 30, you need to use the variable containing the result from calling `Rectangle.new()`:

```diff
    const Rectangle = new NativeClass('Microsoft.Xna.Framework', 'Rectangle');
    const RectangleCtor = Rectangle['void .ctor(int x, int y, int width, int height)'];

    const rectangleInstance = Rectangle.new();
-   const constructorResult = RectangleCtor(rectangleInstance, 1, 2, 3, 4);
+   RectangleCtor(rectangleInstance, 1, 2, 3, 4);

-   tl.log(constructorResult.X);
+   tl.log(rectangleInstance.X);
```

Final code:

```javascript
const Rectangle = new NativeClass('Microsoft.Xna.Framework', 'Rectangle');
const RectangleCtor = Rectangle['void .ctor(int x, int y, int width, int height)'];

const rectangleInstance = Rectangle.new();
RectangleCtor(rectangleInstance, 1, 2, 3, 4);

tl.log(rectangleInstance.X);
```

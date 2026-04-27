# JavaScript API

Mods are written in JavaScript. By default, JavaScript does not provide any methods for working with Terraria or mods. However, these methods are necessary, otherwise JavaScript would be useless. Therefore, TL provides an API (a set of functions) that allows you to work with the game and mods.

The set of available functions depends on the pack structure version (which can be viewed and modified in TL Packer or manually in the `packStructureVersion` field in the pack's `Settings.json`). We strive to ensure that new TL versions support working with all structure versions so that mods don't need to be rewritten after we change some functions. Ideally, mods should be created using the latest pack structure version available at the time of mod creation to access the maximum number of functions.

**Type Conversions:**

In C#, there are concepts of boxing and unboxing. Boxing occurs when an instance of a structure (or primitive) is converted to an object type. Example: `object number = 3` - the primitive `3` is boxed into an object. In C#, boxing is done automatically, but for unboxing you need to specify the concrete type in parentheses (Example: `object boxedNumber = 3; int unboxedNumber = (int) boxedNumber`).

The TL Mod API automatically converts primitive types to their JavaScript equivalents when working with C# objects for convenience. For example, the field `Terraria.ID.ItemID.SummonerEmblem` has a type of `short`, so the code `new NativeClass('Terraria.ID', 'ItemID').SummonerEmblem` automatically converts the returned value to the `Number` type in JavaScript.

These type conversions usually don't cause problems, but sometimes they do.

For example, you might need to pass an object as an argument to a function when creating and filling an `int` array:
```javascript
const Array = new NativeClass('System', 'Array');
const CreateInstance = Array['Array CreateInstance(Type elementType, int length)'];
const GetValue = Array['object GetValue(long index)'];
const SetValue = Array['void SetValue(object value, long index)'];

const Type = new NativeClass('System', 'Type');
const GetType = Type['Type GetType(string typeName)'];

const Int32Type = GetType('System.Int32');

const newArray = CreateInstance(Int32Type, 1);
SetValue(newArray, 20, 0n) // Will throw an error due to type mismatch - an object is needed, but a primitive is passed
SetValue(newArray, NativeObject.wrap(20, 'int'), 0n); // All good
const arrayBoxedValue = GetValue(newArray, 0n); // The type of `arrayBoxedValue` is NativeObject, in other words, a boxed primitive value
const arrayUnboxedValue = NativeObject.unwrap(arrayBoxedValue); // The type of `arrayUnboxedValue` is `Number`
```

In the example above, the `Array.SetValue` method, according to its signature, takes a value of type `object` as the first argument. If you pass a JavaScript `Number` (`20`) instead of a `NativeObject`, the Mod API will not be able to determine which primitive type this number should be converted to (whether it should be passed as `int`, `short`, `byte`, etc.). Therefore, before passing the value, it needs to be wrapped using `NativeObject.wrap`.

The `Array.GetValue` method, according to its signature, returns an object, so `arrayBoxedValue` will not be automatically converted to a JavaScript `Number`. To convert it and perform calculations using standard JavaScript operations, you need to use the `NativeObject.unwrap` function.

`NativeObject.wrap/unwrap` is also used to convert other C# objects to their JavaScript equivalents. For example, calling `NativeObject.wrap('hello', 'string')` will return a wrapped instance of type `string`, and `NativeObject.unwrap(<some string object>)` will return a JavaScript string.

For information on the `NativeObject.wrap/unwrap` methods, see below.

### <a name="Table_of_contents"></a> Table of contents
1. [import.meta.currentDirectory (v22+)](#import.meta.currentDirectory)
1. [NativeArray.cloneResized (v22+)](#NativeArray.cloneResized)
1. [NativeClass.constructor (v22+)](#NativeClass.constructor)
1. [NativeClass.makeGeneric (v22+)](#NativeClass.makeGeneric)
1. [NativeClass.new (v22+)](#NativeClass.new)
1. [NativeObject.unwrap (v27+)](#NativeObject.unwrap)
1. [NativeObject.wrap (v27+)](#NativeObject.wrap)
1. [tl.info.terrariaVersionName (v22+)](#tl.info.terrariaVersionName)
1. [tl.info.terrariaVersionCode (v22+)](#tl.info.terrariaVersionCode)
1. [tl.mod.dataDirectory (v27+)](#tl.mod.dataDirectory)
1. [tl.mod.name (v22+)](#tl.mod.name)
1. [tl.mod.path (v22+)](#tl.mod.path)
1. [tl.mod.uuid (v22+)](#tl.mod.uuid)
1. [tl.mod.packUuid (v22+)](#tl.mod.packUuid)
1. [tl.mod.packStructureVersion (v22+)](#tl.mod.packStructureVersion)
1. [tl.translation.add (v22+)](#tl.translation.add)
1. [tl.file.delete (v27+)](#tl.file.delete)
1. [tl.file.exists (v22+)](#tl.file.exists)
1. [tl.file.read (v22+)](#tl.file.read)
1. [tl.file.write (v27+)](#tl.file.write)
1. [tl.item.registerNew (v22+)](#tl.item.registerNew)
1. [tl.projectile.registerNew (v22+)](#tl.projectile.registerNew)
1. [tl.texture.load (v22+)](#tl.texture.load)
1. [tl.texture.loadAnimation (v22+)](#tl.texture.loadAnimation)
1. [tl.cheatMenu.getItemCategories (v22+)](#tl.cheatMenu.getItemCategories)
1. [tl.cheatMenu.addItemCategory (v22+)](#tl.cheatMenu.addItemCategory)
1. [tl.cheatMenu.addItemToCategory (v22+)](#tl.cheatMenu.addItemToCategory)
1. [tl.cheatMenu.getNpcCategories (v28+)](#tl.cheatMenu.getNpcCategories)
1. [tl.cheatMenu.addNpcCategory (v28+)](#tl.cheatMenu.addNpcCategory)
1. [tl.cheatMenu.addNpcToCategory (v28+)](#tl.cheatMenu.addNpcToCategory)
1. [tl.cheatMenu.getBuffCategories (v28+)](#tl.cheatMenu.getBuffCategories)
1. [tl.cheatMenu.addBuffCategory (v28+)](#tl.cheatMenu.addBuffCategory)
1. [tl.cheatMenu.addBuffToCategory (v28+)](#tl.cheatMenu.addBuffToCategory)
1. [tl.cheatMenu.modControls.add (v34+)](#tl.cheatMenu.modControls.add)
1. [tl.cheatMenu.modControls.removeAll (v34+)](#tl.cheatMenu.modControls.removeAll)
1. [tl.cheatMenu.modControls.button.setTitle (v34+)](#tl.cheatMenu.modControls.button.setTitle)
1. [tl.cheatMenu.modControls.button.setVisible (v34+)](#tl.cheatMenu.modControls.button.setVisible)
1. [tl.cheatMenu.modControls.button.setIcon (v34+)](#tl.cheatMenu.modControls.button.setIcon)
1. [tl.cheatMenu.modControls.button.setOnClickListener (v34+)](#tl.cheatMenu.modControls.button.setOnClickListener)
1. [tl.cheatMenu.modControls.toggle.setTitle (v34+)](#tl.cheatMenu.modControls.toggle.setTitle)
1. [tl.cheatMenu.modControls.toggle.setVisible (v34+)](#tl.cheatMenu.modControls.toggle.setVisible)
1. [tl.cheatMenu.modControls.toggle.setValue (v34+)](#tl.cheatMenu.modControls.toggle.setValue)
1. [tl.cheatMenu.modControls.toggle.setOnValueChangeListener (v34+)](#tl.cheatMenu.modControls.toggle.setOnValueChangeListener)
1. [tl.cheatMenu.modControls.slider.setTitle (v34+)](#tl.cheatMenu.modControls.slider.setTitle)
1. [tl.cheatMenu.modControls.slider.setVisible (v34+)](#tl.cheatMenu.modControls.slider.setVisible)
1. [tl.cheatMenu.modControls.slider.setMinimumValue (v34+)](#tl.cheatMenu.modControls.slider.setMinimumValue)
1. [tl.cheatMenu.modControls.slider.setMaximumValue (v34+)](#tl.cheatMenu.modControls.slider.setMaximumValue)
1. [tl.cheatMenu.modControls.slider.setValue (v34+)](#tl.cheatMenu.modControls.slider.setValue)
1. [tl.cheatMenu.modControls.slider.setValueDescription (v34+)](#tl.cheatMenu.modControls.slider.setValueDescription)
1. [tl.cheatMenu.modControls.slider.setOnValueChangeListener (v34+)](#tl.cheatMenu.modControls.slider.setOnValueChangeListener)
1. [tl.directory.create (v27+)](#tl.directory.create)
1. [tl.directory.delete (v27+)](#tl.directory.delete)
1. [tl.directory.exists (v27+)](#tl.directory.exists)
1. [tl.directory.listDirectories (v27+)](#tl.directory.listDirectories)
1. [tl.directory.listFiles (v27+)](#tl.directory.listFiles)
1. [tl.path.getName (v27+)](#tl.path.getName)
1. [tl.path.getParentPath (v27+)](#tl.path.getParentPath)
1. [tl.path.join (v27+)](#tl.path.join)
1. [tl.log (v22+)](#tl.log)

--------------------------------------------------------------------------

<a name="import.meta.currentDirectory"></a>
```javascript
import.meta.currentDirectory String
```

**Description:** returns the path to the folder of the current script.

**Version:** 22 and above

**Example:**

`main.js`
```javascript
import { callScript } from 'inner/script.js'

callScript();
```

`inner/script.js`
```javascript
export function callScript() {
    tl.log(import.meta.currentDirectory)
}
```

**Log content:** "inner"

**[⬆ Table of Contents](#Table_of_contents)**

--------------------------------------------------------------------------

<a name="NativeArray.cloneResized"></a>
```javascript
NativeArray.cloneResized(number newLength) -> NativeArray
```

**Description:** creates a new array (an instance of the `NativeArray` class) of size `newLength` and copies elements from the old array into it

**Version:** 22 and above

**Example:**

`main.js`
```javascript
const Main = new NativeClass('Terraria', 'Main');

const initial = Main.itemFrame; // int[]
tl.log('Before cloning:');
tl.log('  Initial length = ' + initial.length);

const cloned = initial.cloneResized(initial.length + 1);
tl.log('After cloning:');
tl.log('  Initial length = ' + initial.length);
tl.log('  Cloned length = ' + cloned.length);
tl.log('  Last cloned value = ' + cloned[cloned.length - 1]);

tl.log('Before updating cloned:');
tl.log('  Initial[0] = ' + initial[0]);
tl.log('  Cloned[0] = ' + cloned[0]);

cloned[0] = 1234567;
tl.log('After updating cloned:');
tl.log('  Initial[0] = ' + initial[0]);
tl.log('  Cloned[0] = ' + cloned[0]);
```

**Log content:**
```
Before cloning:
  Initial length = 401
After cloning:
  Initial length = 401
  Cloned length = 402
  Last cloned value = 0
Before updating cloned
  Initial[0] = 0
  Cloned[0] = 0
After updating cloned:
  Initial[0] = 0
  Cloned[0] = 1234567
```

**[⬆ Table of Contents](#Table_of_contents)**

--------------------------------------------------------------------------

<a name="NativeClass.constructor"></a>
```javascript
new NativeClass(String namespace, String name)
```

**Description:** creates a new instance of the `NativeClass`. This class allows you to work with methods from C#

**Version:** 22 and above

**Example:**

`main.js`
```javascript
const ItemID = new NativeClass('Terraria.ID', 'ItemID');
tl.log(ItemID.SummonerEmblem);
```

**Log content:** `2998`

**[⬆ Table of Contents](#Table_of_contents)**

--------------------------------------------------------------------------

<a name="NativeClass.makeGeneric"></a>
```javascript
NativeClass.makeGeneric(NativeClass[] types) -> NativeClass
```

**Description:** allows working with generic C# classes

**Version:** 22 and above

**Example:**

`main.js`
```javascript
const List = new NativeClass('System.Collections.Generic', 'List`1');
const Int32Type = new NativeClass('System', 'Int32');

const IntList = List.makeGeneric(Int32Type);

const list = IntList.new();
list['void .ctor()']();

list.Add(5);
list.Add(10);
list.Add(15);

const lastItem = list['int get_Item(int index)'](2);

tl.log(lastItem);
```

**Log content:** `15`

**[⬆ Table of Contents](#Table_of_contents)**

--------------------------------------------------------------------------

<a name="NativeClass.new"></a>
```javascript
NativeClass.new() -> NativeObject
```

**Description:** allows creating instances of objects

**Important:** after creating an object, you must call one of the class constructors on the created instance. If this is not done, the object's fields will be uninitialized, which can lead to unexpected problems when working with the object

**Version:** 22 and above

**Example:**

`main.js`
```javascript
const Viewport = new NativeClass('Microsoft.Xna.Framework.Graphics', 'Viewport');

const instance = Viewport.new();
instance['void .ctor(int x, int y, int width, int height)'](1, 2, 3, 4);

tl.log(instance.Y);
```

**Log content:** `2`

**[⬆ Table of Contents](#Table_of_contents)**

--------------------------------------------------------------------------

<a name="NativeClass.property"></a>
```javascript
NativeClass.property or NativeClass["property"]
```

**Description:** allows working with methods/properties/fields of a C# class

**Version:** 22 and above

**Example 1 - static field:**

`main.js`
```javascript
const ItemID = new NativeClass('Terraria.ID', 'ItemID');
tl.log(ItemID.SummonerEmblem);
tl.log(ItemID["SummonerEmblem"]);
```

**Log content:**
```
2998
2998
```

**Example 2 - static method:**

`main.js`
```javascript
const Path = new NativeClass('System.IO', 'Path');
const method1 = Path.GetExtension; // Works because Path has only one method named GetExtension
const method2 = Path['string GetExtension(string path)'];
tl.log(method1('file.txt'));
tl.log(method2('file.txt'));
```

**Log content:**
```
.txt
.txt
```

**[⬆ Table of Contents](#Table_of_contents)**

--------------------------------------------------------------------------

<a name="NativeObject.unwrap"></a>
```javascript
static NativeObject.unwrap(NativeObject wrappedValue) -> Any
```

**Description:** сonverts C# objects to JavaScript objects

**Version:** 27 and above

**Example:**

`main.js`
```javascript
const Array = new NativeClass('System', 'Array');
const GetValue = Array['object GetValue(long index)'];

const someArray = ... // `someArray` is a NativeObject with an array of `int` inside

const arrayBoxedValue = GetValue(newArray, 0n); // Type of `arrayBoxedValue` is NativeObject
const arrayUnboxedValue = NativeObject.unwrap(arrayBoxedValue); // Type of `arrayUnboxedValue` is `Number`
```

**[⬆ Table of Contents](#Table_of_contents)**

--------------------------------------------------------------------------

<a name="NativeObject.wrap"></a>
```javascript
static NativeObject.wrap(Any value, String type) -> NativeObject
type - byte | sbyte | short | ushort | int | uint | long | ulong | float | double | bool | char | string
```

**Description:** converts JavaScript objects to C# objects

**Version:** 27 and above

**Example:**

`main.js`
```javascript
const Array = new NativeClass('System', 'Array');
const SetValue = Array['void SetValue(object value, long index)'];

const someArray = ... // someArray is a NativeObject with an array of int inside

const valueToSetUnboxed = 20; // Type of valueToSetUnboxed is Number
const valueToSetBoxed = NativeObject.wrap(valueToSetUnboxed, 'int'); // Type of valueToSetBoxed is NativeObject
SetValue(someArray, valueToSetBoxed, 0n);
```

**[⬆ Table of Contents](#Table_of_contents)**

--------------------------------------------------------------------------

<a name="tl.info.terrariaVersionName"></a>
```javascript
tl.info.terrariaVersionName String
```

**Description:** returns the string version of Terraria

**Version:** 22 and above

**Example:**

`main.js`:
```javascript
tl.log(tl.info.terrariaVersionName)
```

**Log content:** `"1.4.0.5.2.1"`

**[⬆ Table of Contents](#Table_of_contents)**

--------------------------------------------------------------------------

<a name="tl.info.terrariaVersionCode"></a>
```javascript
tl.info.terrariaVersionCode Integer
```

**Description:** returns the integer version of Terraria

**Version:** 22 and above

**Example:**


`main.js`:
```javascript
tl.log(tl.info.terrariaVersionCode)
```

**Log content:** `300543`

**[⬆ Table of Contents](#Table_of_contents)**

--------------------------------------------------------------------------

<a name="tl.mod.name"></a>
```javascript
tl.mod.name String
```

**Description:** returns the pack name taken from the `title` field of the `Settings.json` file

**Version:** 22 and above

**Example:**
`Settings.json`:
```json
{
    "title": "Interesting pack"
}
```

```javascript
tl.log(tl.mod.name);
```

**Log content:** `"Interesting pack"`

**[⬆ Table of Contents](#Table_of_contents)**

--------------------------------------------------------------------------

<a name="tl.mod.path"></a>
```javascript
tl.mod.path String
```

**Description:** returns the path to the mod directory on the user's device. TL functions that work with files consider this path as the root directory where the required file path is searched. For example, `tl.file.read("some_file.txt")` will read the file from the folder `tl.mod.path + '/some_file.txt'`, this happens implicitly

**Version:** 22 and above

**Example:**
`main.js`
```javascript
tl.log(tl.mod.path);
```

**Log content:** `"/storage/emulated/0/Android/data/com.pixelcurves.terlauncher/tl_files/packs/7634960c-2c5a-4509-b586-c26a35fa5546/Modified/1.mod"`

**[⬆ Table of Contents](#Table_of_contents)**

--------------------------------------------------------------------------

<a name="tl.mod.uuid"></a>
```javascript
tl.mod.uuid String
```

**Description:** returns the `id` of the mod - the `id` field inside the `<mod_dir>.json` file

**Version:** 22 and above

**Example:** 
`<mod_dir>.json`:
```json
{
    "id": "ae7d54e7-c8db-4d66-bb50-713c76b76d59"
}
```

```javascript
tl.log(tl.mod.uuid)
```

**Log content:** ae7d54e7-c8db-4d66-bb50-713c76b76d59

**[⬆ Table of Contents](#Table_of_contents)**

--------------------------------------------------------------------------

<a name="tl.mod.packUuid"></a>
```javascript
tl.mod.packUuid String
```

**Description:** returns the `id` of the mod's pack - the `guid` field inside the `Settings.json` file

**Version:** 22 and above

**Example:**

`Settings.json`:
```json
{
    "packStructureVersion": 17,
    "title": "Bosses stop spawn mobs",
    "guid": "7634960c-2c5a-4509-b586-c26a35fa5546"
}
```

```javascript
tl.log(tl.mod.packUuid)
```

**Log content:** 7634960c-2c5a-4509-b586-c26a35fa5546

**[⬆ Table of Contents](#Table_of_contents)**

--------------------------------------------------------------------------

<a name="tl.mod.packStructureVersion"></a>
```javascript
tl.mod.packStructureVersion Integer
```

**Description:** returns the pack structure version of the mod - the `packStructureVersion` field inside the `Settings.json` file

**Version:** 22 and above

**Example:**

`Settings.json`:
```json
{
    "packStructureVersion": 17,
    "title": "Bosses stop spawn mobs",
    "guid": "7634960c-2c5a-4509-b586-c26a35fa5546"
}
```

```javascript
tl.log(tl.mod.packStructureVersion)
```

**Log content:** "17"

**[⬆ Table of Contents](#Table_of_contents)**

--------------------------------------------------------------------------

<a name="tl.mod.dataDirectory"></a>
```javascript
tl.mod.dataDirectory String
```

**Description:** returns the directory where files are saved when the pack is updated. Use this folder to store mod data

**Version:** 27 and above

**Example 1 (output path):**

`main.js`
```javascript
tl.log(tl.mod.dataDirectory)
```

**Log content:** "data"

**Example 2 (saving and restoring data):**

`main.js`
```javascript
function saveData(dataString) {
    tl.directory.create(tl.mod.dataDirectory);
    tl.file.write(tl.mod.dataDirectory + "/some_data.json", dataString);
}

function restoreData() {
    tl.directory.create(tl.mod.dataDirectory);
    return tl.file.read(tl.mod.dataDirectory + "/some_data.json");
}

saveData("Hello everyone");
tl.log(restoreData());
```

**Log content:** "Hello everyone"

**[⬆ Table of Contents](#Table_of_contents)**

--------------------------------------------------------------------------

<a name="tl.translation.add"></a>
```javascript
tl.translation.add(String languageCode, String jsonContents)
```

**Description:** adds a translation for the specified language

**Version:** 22 and above

**Example:** TBD

**[⬆ Table of Contents](#Table_of_contents)**

--------------------------------------------------------------------------

<a name="tl.file.delete"></a>
```javascript
tl.file.delete(String filePath) -> Boolean
```

**Description:** deletes the file at the specified path and returns `true` if the deletion is successful

**Version:** 27 and above

**Example:**

`main.js`:
```javascript
tl.file.write("test.txt", "Hello");
tl.log(tl.file.delete("test.txt"));
```

**Log content:** "true"

**[⬆ Table of Contents](#Table_of_contents)**


--------------------------------------------------------------------------

<a name="tl.file.exists"></a>
```javascript
tl.file.exists(String filePath) -> Boolean
```

**Description:** checks for the existence of a file at the specified path

**Version:** 22 and above

**Example:**

`main.js`:
```javascript
tl.file.write("test.txt", "Hello");
tl.log(tl.file.exists("test.txt"));
```

**Log content:** "true"

**[⬆ Table of Contents](#Table_of_contents)**

--------------------------------------------------------------------------

<a name="tl.file.read"></a>
```javascript
tl.file.read(String filePath) -> String
```

**Description:** reads text from a file in UTF-8 encoding and returns it as a string

**Version:** 27 and above

**Example:**

`main.js`:
```javascript
tl.file.write("test.txt", "Hello");
tl.log(tl.file.read("test.txt"));
```

**Log content:** "Hello"

**[⬆ Table of Contents](#Table_of_contents)**

--------------------------------------------------------------------------

<a name="tl.file.write"></a>
```javascript
tl.file.write(String filePath, String data)
```

**Description:** writes text to a file in UTF-8 encoding

**Version:** 27 and above

**Example:**

`main.js`:
```javascript
tl.file.write("test.txt", "Hello");
tl.log(tl.file.read("test.txt"));
```

**Log content:** "Hello"

**[⬆ Table of Contents](#Table_of_contents)**

--------------------------------------------------------------------------

<a name="tl.item.registerNew"></a>
```javascript
tl.item.registerNew(String itemName) -> Integer
```

**Description:** adds a new item with the name `itemName` to the game and returns its ID

**Version:** 22 and above

**Example:**
```javascript
let itemId = tl.item.registerNew("Some cool item");
tl.log(itemId);
```

**Log content:** "6000"

**[⬆ Table of Contents](#Table_of_contents)**

--------------------------------------------------------------------------

<a name="tl.projectile.registerNew"></a>
```javascript
tl.projectile.registerNew(String projectileName) -> Int
```

**Description:** adds a new projectile with the name `projectileName` to the game and returns its ID

**Version:** 22 and above

**Example:**
```javascript
let projectileId = tl.projectile.registerNew("Some cool projectile");
tl.log(projectileId);
```

**Log content:** "1022"

**[⬆ Table of Contents](#Table_of_contents)**

--------------------------------------------------------------------------

<a name="tl.texture.load"></a>
```javascript
tl.texture.load(String filePath) -> NativeObject (Xna Texture2D)
```

**Description:** loads an image in `.png` format from a file, converts it to Xna Texture2D, and returns it

**Version:** 22 and above

**Example:**
```javascript
let myTexture = tl.texture.load("textures/myLovelyTexture.png");
```

**[⬆ Table of Contents](#Table_of_contents)**

--------------------------------------------------------------------------

<a name="tl.texture.loadAnimation"></a>
```javascript
tl.texture.loadAnimation(String filePath, Integer horizontalFramesCount, Integer millisPerFrame) -> NativeObject (Xna Texture2D)
```

**Description:** TBD

**Version:** 22 and above

**Example:** TBD

**[⬆ Table of Contents](#Table_of_contents)**

--------------------------------------------------------------------------

<a name="tl.cheatMenu.getItemCategories"></a>
```javascript
tl.cheatMenu.getItemCategories() -> String[]
```

**Description:** returns the current list of item categories in the cheat menu

**Version:** 22 and above

**Example:**

`main.js`:
```javascript
tl.log(tl.cheatMenu.getItemCategories())
```

**Log content:** "all,tile,wall,pick,axe,hammer,armor,melee,summon,magic,ranged,thrown,accessory,wings,shield,mount,expert,potion,fishingPole,questItem,helmet,breastplate,boots,painting,mod,redirected,redirectedAnimated"

**[⬆ Table of Contents](#Table_of_contents)**

--------------------------------------------------------------------------

<a name="tl.cheatMenu.addItemCategory"></a>
```javascript
tl.cheatMenu.addItemCategory(String categoryName, String iconPath) -> String
```

**Description:** adds a new category to the list of item categories in the cheat menu and returns its name ("<mod id>: <category name>") in the category list

**Version:** 22 and above

**Example:**

`main.js`:
```javascript
tl.log(tl.cheatMenu.addItemCategory("animated category", "textures/animated.gif"));
tl.log(tl.cheatMenu.addItemCategory("static category", "textures/static.webp"));
```

**Log content:**
```
00000000-0000-0001-0000-000000000001: animated category
00000000-0000-0001-0000-000000000001: static category
```

**[⬆ Table of Contents](#Table_of_contents)**

--------------------------------------------------------------------------

<a name="tl.cheatMenu.addItemToCategory"></a>
```javascript
tl.cheatMenu.addItemToCategory(String categoryName, int id) -> Boolean
```

**Description:** adds an item to the specified item category in the cheat menu and returns whether the addition was successful (unsuccessful if the category with the specified name is not found)

**Version:** 22 and above

**Example:**

`main.js`:
```javascript
let categoryName = tl.cheatMenu.addItemCategory("static category", "textures/static.webp");
tl.cheatMenu.addItemToCategory(categoryName, 10);
tl.cheatMenu.addItemToCategory(categoryName, 201);
```

**[⬆ Table of Contents](#Table_of_contents)**

--------------------------------------------------------------------------

<a name="tl.cheatMenu.getNpcCategories"></a>
```javascript
tl.cheatMenu.getNpcCategories() -> String[]
```

**Description:** returns the current list of NPC categories in the cheat menu

**Version:** 28 and above

**Example:**

`main.js`:
```javascript
tl.log(tl.cheatMenu.getNpcCategories())
```

**Log content:** "all,enemy,boss,npc,friendly,mod,redirected,redirectedAnimated"

**[⬆ Table of Contents](#Table_of_contents)**

--------------------------------------------------------------------------

<a name="tl.cheatMenu.addNpcCategory"></a>
```javascript
tl.cheatMenu.addNpcCategory(String categoryName, String iconPath) -> String
```

**Description:** adds a new category to the list of NPC categories in the cheat menu and returns its name ("<mod id>: <category name>") in the category list

**Version:** 28 and above

**Example:**

`main.js`:
```javascript
tl.log(tl.cheatMenu.addNpcCategory("animated category", "textures/animated.gif"));
tl.log(tl.cheatMenu.addNpcCategory("static category", "textures/static.webp"));
```

**Log content:**
```
00000000-0000-0001-0000-000000000001: animated category
00000000-0000-0001-0000-000000000001: static category
```

**[⬆ Table of Contents](#Table_of_contents)**

--------------------------------------------------------------------------

<a name="tl.cheatMenu.addNpcToCategory"></a>
```javascript
tl.cheatMenu.addNpcToCategory(String categoryName, int id) -> Boolean
```

**Description:** adds a NPC to the specified NPC category in the cheat menu and returns whether the addition was successful (unsuccessful if the category with the specified name is not found)

**Version:** 28 and above

**Example:**

`main.js`:
```javascript
let categoryName = tl.cheatMenu.addNpcCategory("static category", "textures/static.webp");
tl.cheatMenu.addNpcToCategory(categoryName, 10);
tl.cheatMenu.addNpcToCategory(categoryName, 201);
```

**[⬆ Table of Contents](#Table_of_contents)**

--------------------------------------------------------------------------

<a name="tl.cheatMenu.getBuffCategories"></a>
```javascript
tl.cheatMenu.getBuffCategories() -> String[]
```

**Description:** returns the current list of buff categories in the cheat menu

**Version:** 28 and above

**Example:**

`main.js`:
```javascript
tl.log(tl.cheatMenu.getBuffCategories())
```

**Log content:** "all,buff,debuff,weaponBuff,mod"

**[⬆ Table of Contents](#Table_of_contents)**

--------------------------------------------------------------------------

<a name="tl.cheatMenu.addBuffCategory"></a>
```javascript
tl.cheatMenu.addBuffCategory(String categoryName, String iconPath) -> String
```

**Description:** adds a new category to the list of buff categories in the cheat menu and returns its name ("<mod id>: <category name>") in the category list

**Version:** 28 and above

**Example:**

`main.js`:
```javascript
tl.log(tl.cheatMenu.addBuffCategory("animated category", "textures/animated.gif"));
tl.log(tl.cheatMenu.addBuffCategory("static category", "textures/static.webp"));
```

**Log content:**
```
00000000-0000-0001-0000-000000000001: animated category
00000000-0000-0001-0000-000000000001: static category
```

**[⬆ Table of Contents](#Table_of_contents)**

--------------------------------------------------------------------------

<a name="tl.cheatMenu.addBuffToCategory"></a>
```javascript
tl.cheatMenu.addBuffToCategory(String categoryName, int id) -> Boolean
```

**Description:** adds an buff to the specified buff category in the cheat menu and returns whether the addition was successful (unsuccessful if the category with the specified name is not found)

**Version:** 28 and above

**Example:**

`main.js`:
```javascript
let categoryName = tl.cheatMenu.addBuffCategory("static category", "textures/static.webp");
tl.cheatMenu.addBuffToCategory(categoryName, 10);
tl.cheatMenu.addBuffToCategory(categoryName, 201);
```

**[⬆ Table of Contents](#Table_of_contents)**

--------------------------------------------------------------------------

<a name="tl.cheatMenu.modControls.add"></a>
```javascript
tl.cheatMenu.modControls.add(String controlType) -> String
```

**Description:** adds a new control for the current mod and returns its id. All controls are shown in the mod panel inside the cheat menu. `controlType` must be one of: `"button"`, `"toggle"`, or `"slider"`

**Version:** 34 and above

**Example:**

`main.js`:
```javascript
const buttonId = tl.cheatMenu.modControls.add("button");
const toggleId = tl.cheatMenu.modControls.add("toggle");
const sliderId = tl.cheatMenu.modControls.add("slider");

tl.log(buttonId);
tl.log(toggleId);
tl.log(sliderId);
```

**Log content:**
```
42f41ad0-ac28-4c89-9dce-cc816bad10c2
7438a82e-8f34-496f-828e-6b4126cc22da
f10ce90c-9ead-4e48-9b95-090b1dcca3d5
```

**[⬆ Table of Contents](#Table_of_contents)**

--------------------------------------------------------------------------

<a name="tl.cheatMenu.modControls.removeAll"></a>
```javascript
tl.cheatMenu.modControls.removeAll()
```

**Description:** removes all custom cheat menu controls added by the current mod

**Version:** 34 and above

**Example:**

`main.js`:
```javascript
tl.cheatMenu.modControls.add("button");
tl.cheatMenu.modControls.add("toggle");
tl.cheatMenu.modControls.removeAll();
```

**[⬆ Table of Contents](#Table_of_contents)**

--------------------------------------------------------------------------

<a name="tl.cheatMenu.modControls.button.setTitle"></a>
```javascript
tl.cheatMenu.modControls.button.setTitle(String controlId, String title)
```

**Description:** sets the button title

**Version:** 34 and above

**Example:**

`main.js`:
```javascript
const buttonId = tl.cheatMenu.modControls.add("button");
tl.cheatMenu.modControls.button.setTitle(buttonId, "Give Zenith");
```

**[⬆ Table of Contents](#Table_of_contents)**

--------------------------------------------------------------------------

<a name="tl.cheatMenu.modControls.button.setVisible"></a>
```javascript
tl.cheatMenu.modControls.button.setVisible(String controlId, Boolean visible)
```

**Description:** sets whether the button is visible

**Version:** 34 and above

**Example:**

`main.js`:
```javascript
const buttonId = tl.cheatMenu.modControls.add("button");
tl.cheatMenu.modControls.button.setVisible(buttonId, false);
```

**[⬆ Table of Contents](#Table_of_contents)**

--------------------------------------------------------------------------

<a name="tl.cheatMenu.modControls.button.setIcon"></a>
```javascript
tl.cheatMenu.modControls.button.setIcon(String controlId, String | undefined filePath)
```

**Description:** sets the button icon file path. Pass `undefined` to remove the icon

**Version:** 34 and above

**Example:**

`main.js`:
```javascript
const buttonId = tl.cheatMenu.modControls.add("button");
tl.cheatMenu.modControls.button.setIcon(buttonId, "textures/icon.png");
```

**[⬆ Table of Contents](#Table_of_contents)**

--------------------------------------------------------------------------

<a name="tl.cheatMenu.modControls.button.setOnClickListener"></a>
```javascript
tl.cheatMenu.modControls.button.setOnClickListener(String controlId, (() -> void) callback)
```

**Description:** sets the callback that is called when the button is pressed

**Version:** 34 and above

**Example:**

`main.js`:
```javascript
const buttonId = tl.cheatMenu.modControls.add("button");
tl.cheatMenu.modControls.button.setTitle(buttonId, "Log click");
tl.cheatMenu.modControls.button.setOnClickListener(buttonId, () => {
    tl.log("Clicked");
});
```

**[⬆ Table of Contents](#Table_of_contents)**

--------------------------------------------------------------------------

<a name="tl.cheatMenu.modControls.toggle.setTitle"></a>
```javascript
tl.cheatMenu.modControls.toggle.setTitle(String controlId, String title)
```

**Description:** sets the toggle title

**Version:** 34 and above

**Example:**

`main.js`:
```javascript
const toggleId = tl.cheatMenu.modControls.add("toggle");
tl.cheatMenu.modControls.toggle.setTitle(toggleId, "Infinite mana");
```

**[⬆ Table of Contents](#Table_of_contents)**

--------------------------------------------------------------------------

<a name="tl.cheatMenu.modControls.toggle.setVisible"></a>
```javascript
tl.cheatMenu.modControls.toggle.setVisible(String controlId, Boolean visible)
```

**Description:** sets whether the toggle is visible

**Version:** 34 and above

**Example:**

`main.js`:
```javascript
const toggleId = tl.cheatMenu.modControls.add("toggle");
tl.cheatMenu.modControls.toggle.setVisible(toggleId, false);
```

**[⬆ Table of Contents](#Table_of_contents)**

--------------------------------------------------------------------------

<a name="tl.cheatMenu.modControls.toggle.setValue"></a>
```javascript
tl.cheatMenu.modControls.toggle.setValue(String controlId, Boolean value)
```

**Description:** sets the current toggle value

**Version:** 34 and above

**Example:**

`main.js`:
```javascript
const toggleId = tl.cheatMenu.modControls.add("toggle");
tl.cheatMenu.modControls.toggle.setTitle(toggleId, "Infinite mana");
tl.cheatMenu.modControls.toggle.setValue(toggleId, true);
```

**[⬆ Table of Contents](#Table_of_contents)**

--------------------------------------------------------------------------

<a name="tl.cheatMenu.modControls.toggle.setOnValueChangeListener"></a>
```javascript
tl.cheatMenu.modControls.toggle.setOnValueChangeListener(String controlId, ((Boolean newValue) -> void) callback)
```

**Description:** sets the callback that is called when the toggle value changes. The new value passed to the callback is **not** automatically applied to the toggle. If you want the toggle to update the checked UI state, you must set its value inside the callback

**Version:** 34 and above

**Example:**

`main.js`:
```javascript
const toggleId = tl.cheatMenu.modControls.add("toggle");
tl.cheatMenu.modControls.toggle.setTitle(toggleId, "Infinite mana");
tl.cheatMenu.modControls.toggle.setOnValueChangeListener(toggleId, (newValue) => {
    tl.log(newValue);
    tl.cheatMenu.modControls.toggle.setValue(toggleId, newValue);
});
```

**[⬆ Table of Contents](#Table_of_contents)**

--------------------------------------------------------------------------

<a name="tl.cheatMenu.modControls.slider.setTitle"></a>
```javascript
tl.cheatMenu.modControls.slider.setTitle(String controlId, String title)
```

**Description:** sets the title for the specified slider control

**Version:** 34 and above

**Example:**

`main.js`:
```javascript
const sliderId = tl.cheatMenu.modControls.add("slider");
tl.cheatMenu.modControls.slider.setTitle(sliderId, "Spawn count");
```

**[⬆ Table of Contents](#Table_of_contents)**

--------------------------------------------------------------------------

<a name="tl.cheatMenu.modControls.slider.setVisible"></a>
```javascript
tl.cheatMenu.modControls.slider.setVisible(String controlId, Boolean visible)
```

**Description:** sets whether the slider is visible

**Version:** 34 and above

**Example:**

`main.js`:
```javascript
const sliderId = tl.cheatMenu.modControls.add("slider");
tl.cheatMenu.modControls.slider.setVisible(sliderId, false);
```

**[⬆ Table of Contents](#Table_of_contents)**

--------------------------------------------------------------------------

<a name="tl.cheatMenu.modControls.slider.setMinimumValue"></a>
```javascript
tl.cheatMenu.modControls.slider.setMinimumValue(String controlId, Int minimumValue)
```

**Description:** sets the minimum slider value

**Version:** 34 and above

**Example:**

`main.js`:
```javascript
const sliderId = tl.cheatMenu.modControls.add("slider");
tl.cheatMenu.modControls.slider.setMinimumValue(sliderId, 10);
```

**[⬆ Table of Contents](#Table_of_contents)**

--------------------------------------------------------------------------

<a name="tl.cheatMenu.modControls.slider.setMaximumValue"></a>
```javascript
tl.cheatMenu.modControls.slider.setMaximumValue(String controlId, Int maximumValue)
```

**Description:** sets the maximum slider value

**Version:** 34 and above

**Example:**

`main.js`:
```javascript
const sliderId = tl.cheatMenu.modControls.add("slider");
tl.cheatMenu.modControls.slider.setMaximumValue(sliderId, 100);
```

**[⬆ Table of Contents](#Table_of_contents)**

--------------------------------------------------------------------------

<a name="tl.cheatMenu.modControls.slider.setValue"></a>
```javascript
tl.cheatMenu.modControls.slider.setValue(String controlId, Int value)
```

**Description:** sets the current slider value

**Version:** 34 and above

**Example:**

`main.js`:
```javascript
const sliderId = tl.cheatMenu.modControls.add("slider");
tl.cheatMenu.modControls.slider.setValue(sliderId, 25);
```

**[⬆ Table of Contents](#Table_of_contents)**

--------------------------------------------------------------------------

<a name="tl.cheatMenu.modControls.slider.setValueDescription"></a>
```javascript
tl.cheatMenu.modControls.slider.setValueDescription(String controlId, String valueDescription)
```

**Description:** sets the text displayed for the current slider value

**Version:** 34 and above

**Example:**

`main.js`:
```javascript
const sliderId = tl.cheatMenu.modControls.add("slider");
tl.cheatMenu.modControls.slider.setValueDescription(sliderId, "25 items");
```

**[⬆ Table of Contents](#Table_of_contents)**

--------------------------------------------------------------------------

<a name="tl.cheatMenu.modControls.slider.setOnValueChangeListener"></a>
```javascript
tl.cheatMenu.modControls.slider.setOnValueChangeListener(String controlId, ((Int newValue) -> void) callback)
```

**Description:** sets the callback that is called when the slider value changes. The new value passed to the callback is **not** automatically applied to the slider. If you want slider to update the UI state, you must set its value inside the callback

**Version:** 34 and above

**Example:**

`main.js`:
```javascript
const sliderId = tl.cheatMenu.modControls.add("slider");
tl.cheatMenu.modControls.slider.setOnValueChangeListener(sliderId, (newValue) => {
    tl.log(newValue);
    tl.cheatMenu.modControls.slider.setValue(sliderId, newValue);
});
```

**Full example:**

`main.js`:
```javascript
const valueDescription = (value) => String(value);

const sliderId = tl.cheatMenu.modControls.add("slider");
tl.cheatMenu.modControls.slider.setTitle(sliderId, "Spawn count");
tl.cheatMenu.modControls.slider.setMinimumValue(sliderId, 10);
tl.cheatMenu.modControls.slider.setMaximumValue(sliderId, 100);
tl.cheatMenu.modControls.slider.setValueDescription(sliderId, valueDescription(10));
tl.cheatMenu.modControls.slider.setOnValueChangeListener(sliderId, (newValue) => {
    tl.log(newValue);
    tl.cheatMenu.modControls.slider.setValue(sliderId, newValue);
    tl.cheatMenu.modControls.slider.setValueDescription(sliderId, valueDescription(newValue));
});
```

**[⬆ Table of Contents](#Table_of_contents)**

--------------------------------------------------------------------------

<a name="tl.directory.create"></a>
```javascript
tl.directory.create(String directoryPath) -> Boolean
```

**Description:** creates a directory with subdirectories at the specified path and returns `true` if the creation is successful 

**Version:** 27 and above

**Example:**

`main.js`:
```javascript
tl.directory.create("files/textures");
tl.log(tl.directory.exists("files/textures"));
```

**Log content:** "true"

**[⬆ Table of Contents](#Table_of_contents)**

--------------------------------------------------------------------------

<a name="tl.directory.delete"></a>
```javascript
tl.directory.delete(String directoryPath) -> Boolean
```

**Description:** deletes the directory at the specified path and returns `true` if the deletion is successful

**Version:** 27 and above

**Example:**

`main.js`:
```javascript
tl.directory.create("files/textures");
tl.log(tl.directory.delete("files/textures"));
```

**Log content:** "true"

**[⬆ Table of Contents](#Table_of_contents)**

--------------------------------------------------------------------------

<a name="tl.directory.exists"></a>
```javascript
tl.directory.exists(String directoryPath) -> Boolean
```

**Description:** checks for the existence of a directory at the specified path

**Version:** 27 and above

**Example:**

`main.js`:
```javascript
tl.directory.create("files/textures");
tl.log(tl.directory.exists("files/textures"));
```

**Log content:** "true"

**[⬆ Table of Contents](#Table_of_contents)**

--------------------------------------------------------------------------

<a name="tl.directory.listDirectories"></a>
```javascript
tl.directory.listDirectories(String directoryPath) -> String[]
```

**Description:** returns a list of directories at the specified path

**Version:** 27 and above

**Example:**

`main.js`:
```javascript
tl.directory.create("files/textures/custom");
tl.directory.create("files/sounds");
tl.file.write("files/file.txt", "Hello");
tl.log(tl.directory.listDirectories("files"));
```

**Log content:** "files/textures","files/sounds"

**[⬆ Table of Contents](#Table_of_contents)**

--------------------------------------------------------------------------

<a name="tl.directory.listFiles"></a>
```javascript
tl.directory.listFiles(String directoryPath) -> String[]
```

**Description:** returns a list of files at the specified path

**Version:** 27 and above

**Example:**

`main.js`:
```javascript
tl.directory.create("files/textures/custom");
tl.directory.create("files/sounds");
tl.file.write("files/file.txt", "Hello");
tl.log(tl.directory.listFiles("files"));
```

**Log content:** "files/file.txt"

**[⬆ Table of Contents](#Table_of_contents)**

--------------------------------------------------------------------------

<a name="tl.path.getName"></a>
```javascript
tl.path.getName(String path) -> String
```

**Описание:** returns the file name from the given path

**Version:** 27 and above

**Example:**

`main.js`:
```javascript
tl.log(tl.path.getName("files/map_data/info.txt"));
```

**Log content:** "info.txt"

**[⬆ Table of Contents](#Table_of_contents)**

--------------------------------------------------------------------------

<a name="tl.path.getParentPath"></a>
```javascript
tl.path.getParentPath(String path) -> String
```

**Описание:** returns the path to the parent directory from the given path

**Version:** 27 and above

**Example:**

`main.js`:
```javascript
tl.log(tl.path.getParentPath("files/map_data/info.txt"));
```

**Log content:** "files/map_data"

**[⬆ Table of Contents](#Table_of_contents)**

--------------------------------------------------------------------------

<a name="tl.path.join"></a>
```javascript
tl.path.join(String... paths) -> String
```

**Описание:** joins the given path segments into a single path

**Version:** 27 and above

**Example:**

`main.js`:
```javascript
tl.log(tl.path.join("files", "map_data", "info.txt"));
```

**Log content:** "files/map_data/info.txt"

**[⬆ Table of Contents](#Table_of_contents)**

--------------------------------------------------------------------------

<a name="tl.log"></a>
```javascript
tl.log(Object data)
```

**Description:** logs the passed object

**Version:** 22 and above

**Example:**

`main.js`:
```javascript
tl.log("Hello world!")
```

**Log content:** "Hello world!"

**[⬆ Table of Contents](#Table_of_contents)**
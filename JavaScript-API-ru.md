# JavaScript API

Моды пишутся на JavaScript. По умолчанию JavaScript не предоставляет ни методов для работы с Terraria, ни методов для работы с модами. Но все эти методы нужны, иначе толку от JavaScript никакого. В связи с этим TL предоставляет API (набор функций), который позволяет работать с игрой и модами.

Набор доступных функций зависит от версии структуры пака (её можно увидеть и изменить в TL Packer или вручную в поле `packStructureVersion` в `Settings.json` пака). Мы стараемся делать так, чтобы новые версии TL поддерживали работу со всеми версиями структур, чтобы не нужно было переписывать моды после того, как мы изменили часть функций. В идеале, стоит создавать моды под последнюю версию структуры пака на момент создания мода, чтобы получить доступ к наибольшему количеству функций.

**Преобразования типов:**

В C# есть понятия упаковки и распаковки (boxing и unboxing соответственно). Упаковка происходит, когда экземпляр структуры (или примитива) приводится к типу объекта. Пример: `object number = 3` - примитив `3` упаковывается в объект. В C# упаковка производится автоматически, а для распаковки нужно указать конкретный тип в скобках (Пример: `object boxedNumber = 3; int unboxedNumber = (int) boxedNumber`).

TL Mod API при работе с объектами C# автоматически выполняет приведение примитивных типов к аналогам в JavaScript для удобства работы с ними. К примеру поле `Terraria.ID.ItemID.SummonerEmblem` имеет тип `short`, поэтому код `new NativeClass('Terraria.ID', 'ItemID').SummonerEmblem` автоматически преобразует возвращённое значение к типу `Number` в JavaScript.

Данные приведения в большинстве случаев не вызывают проблем, но иногда всё же вызывают.

К примеру, может потребоваться передать объект в качестве аргумента в функцию при создании и заполнении массива `int`:
```javascript
const Array = new NativeClass('System', 'Array');
const CreateInstance = Array['Array CreateInstance(Type elementType, int length)'];
const GetValue = Array['object GetValue(long index)'];
const SetValue = Array['void SetValue(object value, long index)'];

const Type = new NativeClass('System', 'Type');
const GetType = Type['Type GetType(string typeName)'];

const Int32Type = GetType('System.Int32');

const newArray = CreateInstance(Int32Type, 1);
SetValue(newArray, 20, 0n) // Выбросит ошибку из-за несоотвествия типов - нужен объект, а передаётся примитив
SetValue(newArray, NativeObject.wrap(20, 'int'), 0n); // Всё хорошо
const arrayBoxedValue = GetValue(newArray, 0n); // Тип `arrayBoxedValue` - NativeObject, другими словами, упакованное примитивное значение
const arrayUnboxedValue = NativeObject.unwrap(arrayBoxedValue); // Тип `arrayUnboxedValue` - `Number`
```

В примере выше метод `Array.SetValue` согласно сигнатуре принимает первым аргументом значение типа `object`. Если вместо `NativeObject` передать JavaScript `Number` (`20`), то Mod API не сможет понять, к какому типу примитива это число нужно преобразовать (нужно ли передать `int`, или `short`, или `byte` и т.п.). Поэтому перед передачей значения его нужно упаковать с помощью `NativeObject.wrap`.

Метод же `Array.GetValue` согласно сигнатуре возвращает объект, поэтому `arrayBoxedValue` не будет автоматически преобразован в JavaScript `Number`. Для его преобразования и вычислений с помощью стандартных JavaScript операций нужно использовать функцию `NativeObject.unwrap`.

`NativeObject.wrap/unwrap` также используется для преобразования других C# объектов в их аналоги в JavaScript. К примеру, вызов `NativeObject.wrap('hello', 'string')` вернёт упакованный экземпляр типа `string`, а `NativeObject.unwrap(<some string object>)` вернёт JavaScript строку.

Информацию по методам `NativeObject.wrap/unwrap` смотри ниже.

### <a name="Table_of_contents"></a> Оглавление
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

**Описание:** возвращает путь к папке текущего скрипта.

**Версия:** 22 и выше

**Пример:**

`main.js`:
```javascript
import { callScript } from 'inner/script.js'

callScript();
```

`inner/script.js`:
```javascript
export function callScript() {
    tl.log(import.meta.currentDirectory)
}
```

**Содержимое лога:** "inner"

**[⬆ Оглавление](#Table_of_contents)**

--------------------------------------------------------------------------

<a name="NativeClass.constructor"></a>
```javascript
new NativeClass(String namespace, String name)
```

**Описание:** создаёт новый экземпляр класса `NativeClass`. Этот класс позволяет работать с методами из C#

**Версия:** 22 и выше

**Пример:**

`main.js`
```javascript
const ItemID = new NativeClass('Terraria.ID', 'ItemID');
tl.log(ItemID.SummonerEmblem);
```

**Содержимое лога:** `2998`

**[⬆ Оглавление](#Table_of_contents)**

--------------------------------------------------------------------------

<a name="NativeArray.cloneResized"></a>
```javascript
NativeArray.cloneResized(number newLength) -> NativeArray
```

**Описание:** создаёт новый массив (экземпляр класса `NativeArray`) размера `newLength` и копирует в него элементы из старого массива

**Версия:** 22 и выше

**Пример:**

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

**Содержимое лога:**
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

**[⬆ Оглавление](#Table_of_contents)**

--------------------------------------------------------------------------

<a name="NativeClass.makeGeneric"></a>
```javascript
NativeClass.makeGeneric(NativeClass[] types) -> NativeClass
```

**Описание:** позволяет работать с generic C# классами

**Версия:** 22 и выше

**Пример:**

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

**Содержимое лога:** `15`

**[⬆ Оглавление](#Table_of_contents)**

--------------------------------------------------------------------------

<a name="NativeClass.new"></a>
```javascript
NativeClass.new() -> NativeObject
```

**Описание:** позволяет создавать экземпляры объектов

**Важно:** после создания объекта необходимо вызвать один из конструкторов класса на созданном экземпляре. Если этого не сделать, то поля объекта будут неинициализированы, что может привести к неожиданным проблемам при работе с объектом

**Версия:** 22 и выше

**Пример:**

`main.js`
```javascript
const Viewport = new NativeClass('Microsoft.Xna.Framework.Graphics', 'Viewport');

const instance = Viewport.new();
instance['void .ctor(int x, int y, int width, int height)'](1, 2, 3, 4);

tl.log(instance.Y);
```

**Содержимое лога:** `2`

**[⬆ Оглавление](#Table_of_contents)**

--------------------------------------------------------------------------

<a name="NativeClass.property"></a>
```javascript
NativeClass.property или NativeClass["property"]
```

**Описание:** позволяет работать с методами/свойствами/полями C# класса

**Версия:** 22 и выше

**Пример 1 - статическое поле:**

`main.js`
```javascript
const ItemID = new NativeClass('Terraria.ID', 'ItemID');
tl.log(ItemID.SummonerEmblem);
tl.log(ItemID["SummonerEmblem"]);
```

**Содержимое лога:**
```
2998
2998
```

**Пример 2 - статический метод:**

`main.js`
```javascript
const Path = new NativeClass('System.IO', 'Path');
const method1 = Path.GetExtension; // работает, т.к. у Path есть только один метод с именем GetExtension
const method2 = Path['string GetExtension(string path)'];
tl.log(method1('file.txt'));
tl.log(method2('file.txt'));
```

**Содержимое лога:**
```
.txt
.txt
```

**[⬆ Оглавление](#Table_of_contents)**

--------------------------------------------------------------------------

<a name="NativeObject.unwrap"></a>
```javascript
static NativeObject.unwrap(NativeObject wrappedValue) -> Any
```

**Описание:** преобразовывает объекты C# в JavaScript объекты

**Версия:** 27 и выше

**Пример:**

`main.js`
```javascript
const Array = new NativeClass('System', 'Array');
const GetValue = Array['object GetValue(long index)'];

const someArray = ... // Тип `someArray` - NativeObject c массивом `int` внутри 

const arrayBoxedValue = GetValue(newArray, 0n); // Тип `arrayBoxedValue` - NativeObject
const arrayUnboxedValue = NativeObject.unwrap(arrayBoxedValue); // Тип `arrayUnboxedValue` - `Number`
```

**[⬆ Оглавление](#Table_of_contents)**

--------------------------------------------------------------------------

<a name="NativeObject.wrap"></a>
```javascript
static NativeObject.wrap(Any value, String type) -> NativeObject
type - byte | sbyte | short | ushort | int | uint | long | ulong | float | double | bool | char | string
```

**Описание:** преобразовывает JavaScript объекты в C# объекты

**Версия:** 27 и выше

**Пример:**

`main.js`
```javascript
const Array = new NativeClass('System', 'Array');
const SetValue = Array['void SetValue(object value, long index)'];

const someArray = ... // Тип someArray - NativeObject c массивом int внутри 

const valueToSetUnboxed = 20; // Тип valueToSetUnboxed - Number
const valueToSetBoxed = NativeObject.wrap(valueToSetUnboxed, 'int'); // Тип valueToSetBoxed - NativeObject
SetValue(someArray, valueToSetBoxed, 0n);
```

**[⬆ Оглавление](#Table_of_contents)**

--------------------------------------------------------------------------

<a name="tl.info.terrariaVersionName"></a>
```javascript
tl.info.terrariaVersionName String
```

**Описание:** возвращает строковую версию террарии

**Версия:** 22 и выше

**Пример:**

`main.js`:
```javascript
tl.log(tl.info.terrariaVersionName)
```

**Содержимое лога:** `"1.4.0.5.2.1"`

**[⬆ Оглавление](#Table_of_contents)**

--------------------------------------------------------------------------

<a name="tl.info.terrariaVersionCode"></a>
```javascript
tl.info.terrariaVersionCode Integer
```

**Описание:** возвращает целочисленную версию террарии

**Версия:** 22 и выше

**Пример:**


`main.js`:
```javascript
tl.log(tl.info.terrariaVersionCode)
```

**Содержимое лога:** `300543`

**[⬆ Оглавление](#Table_of_contents)**

--------------------------------------------------------------------------

<a name="tl.mod.name"></a>
```javascript
tl.mod.name String
```

**Описание:** возвращает название пака, взятое из поля `title` файла `Settings.json`

**Версия:** 22 и выше

**Пример:**
`Settings.json`:
```json
{
    "title": "Интересный пак"
}
```

```javascript
tl.log(tl.mod.name);
```

**Содержимое лога:** `"Интересный пак"`

**[⬆ Оглавление](#Table_of_contents)**

--------------------------------------------------------------------------

<a name="tl.mod.path"></a>
```javascript
tl.mod.path String
```

**Описание:** возвращает путь к директории мода на устройстве пользователя. Функции TL, работающие с файлами, считают этот путь корневой директорией, в которой ищется необходимый путь к файлу. К примеру, `tl.file.read("some_file.txt")` прочитает файл из папки `tl.mod.path + '/some_file.txt'`, это происходит неявно

**Версия:** 22 и выше

**Пример:**
`main.js`
```javascript
tl.log(tl.mod.path);
```

**Содержимое лога:** `"/storage/emulated/0/Android/data/com.pixelcurves.terlauncher/tl_files/packs/7634960c-2c5a-4509-b586-c26a35fa5546/Modified/1.mod"`

**[⬆ Оглавление](#Table_of_contents)**

--------------------------------------------------------------------------

<a name="tl.mod.uuid"></a>
```javascript
tl.mod.uuid String
```

**Описание:** возвращает `id` мода - поле `id` внутри файла `<mod_dir>.json`

**Версия:** 22 и выше

**Пример:** 
`<mod_dir>.json`:
```json
{
    "id": "ae7d54e7-c8db-4d66-bb50-713c76b76d59"
}
```

```javascript
tl.log(tl.mod.uuid)
```

**Содержимое лога:** ae7d54e7-c8db-4d66-bb50-713c76b76d59

**[⬆ Оглавление](#Table_of_contents)**

--------------------------------------------------------------------------

<a name="tl.mod.packUuid"></a>
```javascript
tl.mod.packUuid String
```

**Описание:** возвращает `id` пака с модом - поле `guid` внутри файла `Settings.json`

**Версия:** 22 и выше

**Пример:**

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

**Содержимое лога:** 7634960c-2c5a-4509-b586-c26a35fa5546

**[⬆ Оглавление](#Table_of_contents)**

--------------------------------------------------------------------------

<a name="tl.mod.packStructureVersion"></a>
```javascript
tl.mod.packStructureVersion Integer
```

**Описание:** возвращает версию структуры пака с модом - поле `packStructureVersion` внутри файла `Settings.json`

**Версия:** 22 и выше

**Пример:**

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

**Содержимое лога:** "17"

**[⬆ Оглавление](#Table_of_contents)**

--------------------------------------------------------------------------

<a name="tl.mod.dataDirectory"></a>
```javascript
tl.mod.dataDirectory String
```

**Описание:** возвращает директорию, файлы в которой сохраняются при обновлении пака. Используйте данную папку для хранения данных мода

**Версия:** 27 и выше

**Пример 1 (вывод пути):**

`main.js`
```javascript
tl.log(tl.mod.dataDirectory)
```

**Содержимое лога:** "data"

**Пример 2 (сохранение и чтение данных):**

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

**Содержимое лога:** "Hello everyone"

**[⬆ Оглавление](#Table_of_contents)**

--------------------------------------------------------------------------

<a name="tl.translation.add"></a>
```javascript
tl.translation.add(String languageCode, String jsonContents)
```

**Описание:** добавляет перевод для указанного языка

**Версия:** 22 и выше

**Пример:** TBD

**[⬆ Оглавление](#Table_of_contents)**

--------------------------------------------------------------------------

<a name="tl.file.delete"></a>
```javascript
tl.file.delete(String filePath) -> Boolean
```

**Описание:** удаляет файл по указанному пути и возвращает `true`, если удаление успешно

**Версия:** 27 и выше

**Пример:**

`main.js`:
```javascript
tl.file.write("test.txt", "Hello");
tl.log(tl.file.delete("test.txt"));
```

**Содержимое лога:** "true"

**[⬆ Оглавление](#Table_of_contents)**


--------------------------------------------------------------------------

<a name="tl.file.exists"></a>
```javascript
tl.file.exists(String filePath) -> Boolean
```

**Описание:** проверяет наличие файла по указанному пути

**Версия:** 22 и выше

**Пример:**

`main.js`:
```javascript
tl.file.write("test.txt", "Hello");
tl.log(tl.file.exists("test.txt"));
```

**Содержимое лога:** "true"

**[⬆ Оглавление](#Table_of_contents)**

--------------------------------------------------------------------------

<a name="tl.file.read"></a>
```javascript
tl.file.read(String filePath) -> String
```

**Описание:** читает текст из файла в кодировке utf-8 и возвращает в виде строки

**Версия:** 27 и выше

**Пример:**

`main.js`:
```javascript
tl.file.write("test.txt", "Привет");
tl.log(tl.file.read("test.txt"));
```

**Содержимое лога:** "Привет"

**[⬆ Оглавление](#Table_of_contents)**

--------------------------------------------------------------------------

<a name="tl.file.write"></a>
```javascript
tl.file.write(String filePath, String data)
```

**Описание:** записывает текст в файл в кодировке utf-8

**Версия:** 27 и выше

**Пример:**

`main.js`:
```javascript
tl.file.write("test.txt", "Привет");
tl.log(tl.file.read("test.txt"));
```

**Содержимое лога:** "Привет"

**[⬆ Оглавление](#Table_of_contents)**

--------------------------------------------------------------------------

<a name="tl.item.registerNew"></a>
```javascript
tl.item.registerNew(String itemName) -> Integer
```

**Описание:** добавляет новый предмет с именем `itemName` в игру и возвращает его ID

**Версия:** 22 и выше

**Пример:**
```javascript
let itemId = tl.item.registerNew("Some cool item");
tl.log(itemId);
```

**Содержимое лога:** "6000"

**[⬆ Оглавление](#Table_of_contents)**

--------------------------------------------------------------------------

<a name="tl.projectile.registerNew"></a>
```javascript
tl.projectile.registerNew(String projectileName) -> Int
```

**Описание:** добавляет новый projectile с именем `projectileName` в игру и возвращает его ID

**Версия:** 22 и выше

**Пример:**
```javascript
let projectileId = tl.projectile.registerNew("Some cool projectile");
tl.log(projectileId);
```

**Содержимое лога:** "1022"

**[⬆ Оглавление](#Table_of_contents)**

--------------------------------------------------------------------------

<a name="tl.texture.load"></a>
```javascript
tl.texture.load(String filePath) -> NativeObject (Xna Texture2D)
```

**Описание:** загружает из файла картинку формата `.png`, преобразует её в Xna Texture2D и возвращает её

**Версия:** 22 и выше

**Пример:**
```javascript
let myTexture = tl.texture.load("textures/myLovelyTexture.png");
```

**[⬆ Оглавление](#Table_of_contents)**

--------------------------------------------------------------------------

<a name="tl.texture.loadAnimation"></a>
```javascript
tl.texture.loadAnimation(String filePath, Integer horizontalFramesCount, Integer millisPerFrame) -> NativeObject (Xna Texture2D)
```

**Описание:** TBD

**Версия:** 22 и выше

**Пример:** TBD

**[⬆ Оглавление](#Table_of_contents)**

--------------------------------------------------------------------------

<a name="tl.cheatMenu.getItemCategories"></a>
```javascript
tl.cheatMenu.getItemCategories() -> String[]
```

**Описание:** возвращает текущий список категорий предметов в чит меню

**Версия:** 22 и выше

**Пример:**

`main.js`:
```javascript
tl.log(tl.cheatMenu.getItemCategories())
```

**Содержимое лога:** "all,tile,wall,pick,axe,hammer,armor,melee,summon,magic,ranged,thrown,accessory,wings,shield,mount,expert,potion,fishingPole,questItem,helmet,breastplate,boots,painting,mod,redirected,redirectedAnimated"

**[⬆ Оглавление](#Table_of_contents)**

--------------------------------------------------------------------------

<a name="tl.cheatMenu.addItemCategory"></a>
```javascript
tl.cheatMenu.addItemCategory(String categoryName, String iconPath) -> String
```

**Описание:** добавляет новую категорию в список категорий предметов в чит меню и возвращает её имя ("\<mod id>: \<category name>") в списке категорий

**Версия:** 22 и выше

**Пример:**

`main.js`:
```javascript
tl.log(tl.cheatMenu.addItemCategory("animated category", "textures/animated.gif"));
tl.log(tl.cheatMenu.addItemCategory("static category", "textures/static.webp"));
```

**Содержимое лога:**
```
00000000-0000-0001-0000-000000000001: animated category
00000000-0000-0001-0000-000000000001: static category
```

**[⬆ Оглавление](#Table_of_contents)**

--------------------------------------------------------------------------

<a name="tl.cheatMenu.addItemToCategory"></a>
```javascript
tl.cheatMenu.addItemToCategory(String categoryName, int id) -> Boolean
```

**Описание:** добавляет предмет в заданную категорию предметов в чит меню и возвращает, успешно ли добавление (неуспешно, если категория с заданным именем не найдена)

**Версия:** 22 и выше

**Пример:**

`main.js`:
```javascript
let categoryName = tl.cheatMenu.addItemCategory("static category", "textures/static.webp");
tl.cheatMenu.addItemToCategory(categoryName, 10);
tl.cheatMenu.addItemToCategory(categoryName, 201);
```

**[⬆ Оглавление](#Table_of_contents)**

--------------------------------------------------------------------------

<a name="tl.cheatMenu.getNpcCategories"></a>
```javascript
tl.cheatMenu.getNpcCategories() -> String[]
```

**Описание:** возвращает текущий список категорий НИПов в чит меню

**Версия:** 28 и выше

**Пример:**

`main.js`:
```javascript
tl.log(tl.cheatMenu.getNpcCategories())
```

**Содержимое лога:** "all,enemy,boss,npc,friendly,mod,redirected,redirectedAnimated"

**[⬆ Оглавление](#Table_of_contents)**

--------------------------------------------------------------------------

<a name="tl.cheatMenu.addNpcCategory"></a>
```javascript
tl.cheatMenu.addNpcCategory(String categoryName, String iconPath) -> String
```

**Описание:** добавляет новую категорию в список категорий НИПов в чит меню и возвращает её имя ("\<mod id>: \<category name>") в списке категорий

**Версия:** 28 и выше

**Пример:**

`main.js`:
```javascript
tl.log(tl.cheatMenu.addNpcCategory("static category", "textures/static.webp"));
tl.log(tl.cheatMenu.addNpcCategory("animated category", "textures/animated.gif"));
```

**Содержимое лога:**
```
00000000-0000-0001-0000-000000000001: animated category
00000000-0000-0001-0000-000000000001: static category
```

**[⬆ Оглавление](#Table_of_contents)**

--------------------------------------------------------------------------

<a name="tl.cheatMenu.addNpcToCategory"></a>
```javascript
tl.cheatMenu.addNpcToCategory(String categoryName, int id) -> Boolean
```

**Описание:** добавляет НИПа  в заданную категорию НИПов в чит меню и возвращает, успешно ли добавление (неуспешно, если категория с заданным именем не найдена)

**Версия:** 28 и выше

**Пример:**

`main.js`:
```javascript
let categoryName = tl.cheatMenu.addNpcCategory("static category", "textures/static.webp");
tl.cheatMenu.addNpcToCategory(categoryName, 10);
tl.cheatMenu.addNpcToCategory(categoryName, 201);
```

**[⬆ Оглавление](#Table_of_contents)**

--------------------------------------------------------------------------

<a name="tl.cheatMenu.getBuffCategories"></a>
```javascript
tl.cheatMenu.getBuffCategories() -> String[]
```

**Описание:** возвращает текущий список категорий баффов в чит меню

**Версия:** 28 и выше

**Пример:**

`main.js`:
```javascript
tl.log(tl.cheatMenu.getBuffCategories())
```

**Содержимое лога:** "all,buff,debuff,weaponBuff,mod"

**[⬆ Оглавление](#Table_of_contents)**

--------------------------------------------------------------------------

<a name="tl.cheatMenu.addBuffCategory"></a>
```javascript
tl.cheatMenu.addBuffCategory(String categoryName, String iconPath) -> String
```

**Описание:** добавляет новую категорию в список категорий баффов в чит меню и возвращает её имя ("\<mod id>: \<category name>") в списке категорий

**Версия:** 28 и выше

**Пример:**

`main.js`:
```javascript
tl.log(tl.cheatMenu.addBuffCategory("static category", "textures/static.webp"));
tl.log(tl.cheatMenu.addBuffCategory("animated category", "textures/animated.gif"));
```

**Содержимое лога:**
```
00000000-0000-0001-0000-000000000001: animated category
00000000-0000-0001-0000-000000000001: static category
```

**[⬆ Оглавление](#Table_of_contents)**

--------------------------------------------------------------------------

<a name="tl.cheatMenu.addBuffToCategory"></a>
```javascript
tl.cheatMenu.addBuffToCategory(String categoryName, int id) -> Boolean
```

**Описание:** добавляет бафф  в заданную категорию бафф в чит меню и возвращает, успешно ли добавление (неуспешно, если категория с заданным именем не найдена)

**Версия:** 28 и выше

**Пример:**

`main.js`:
```javascript
let categoryName = tl.cheatMenu.addBuffCategory("static category", "textures/static.webp");
tl.cheatMenu.addBuffToCategory(categoryName, 10);
tl.cheatMenu.addBuffToCategory(categoryName, 201);
```

**[⬆ Оглавление](#Table_of_contents)**

--------------------------------------------------------------------------

<a name="tl.cheatMenu.modControls.add"></a>
```javascript
tl.cheatMenu.modControls.add(String controlType) -> String
```

**Описание:** добавляет новый элемент интерфейса для текущего мода и возвращает его id. Все элементы интерфейса отображаются в панели мода внутри чит меню. `controlType` должен быть одним из: `"button"`, `"toggle"` или `"slider"`

**Версия:** 34 и выше

**Пример:**

`main.js`:
```javascript
const buttonId = tl.cheatMenu.modControls.add("button");
const toggleId = tl.cheatMenu.modControls.add("toggle");
const sliderId = tl.cheatMenu.modControls.add("slider");

tl.log(buttonId);
tl.log(toggleId);
tl.log(sliderId);
```

**Содержимое лога:**
```
42f41ad0-ac28-4c89-9dce-cc816bad10c2
7438a82e-8f34-496f-828e-6b4126cc22da
f10ce90c-9ead-4e48-9b95-090b1dcca3d5
```

**[⬆ Оглавление](#Table_of_contents)**

--------------------------------------------------------------------------

<a name="tl.cheatMenu.modControls.removeAll"></a>
```javascript
tl.cheatMenu.modControls.removeAll()
```

**Описание:** удаляет все элементы интерфейса чит меню, добавленные текущим модом

**Версия:** 34 и выше

**Пример:**

`main.js`:
```javascript
tl.cheatMenu.modControls.add("button");
tl.cheatMenu.modControls.add("toggle");
tl.cheatMenu.modControls.removeAll();
```

**[⬆ Оглавление](#Table_of_contents)**

--------------------------------------------------------------------------

<a name="tl.cheatMenu.modControls.button.setTitle"></a>
```javascript
tl.cheatMenu.modControls.button.setTitle(String controlId, String title)
```

**Описание:** задаёт заголовок кнопки

**Версия:** 34 и выше

**Пример:**

`main.js`:
```javascript
const buttonId = tl.cheatMenu.modControls.add("button");
tl.cheatMenu.modControls.button.setTitle(buttonId, "Give Zenith");
```

**[⬆ Оглавление](#Table_of_contents)**

--------------------------------------------------------------------------

<a name="tl.cheatMenu.modControls.button.setVisible"></a>
```javascript
tl.cheatMenu.modControls.button.setVisible(String controlId, Boolean visible)
```

**Описание:** задаёт видимость кнопки

**Версия:** 34 и выше

**Пример:**

`main.js`:
```javascript
const buttonId = tl.cheatMenu.modControls.add("button");
tl.cheatMenu.modControls.button.setVisible(buttonId, false);
```

**[⬆ Оглавление](#Table_of_contents)**

--------------------------------------------------------------------------

<a name="tl.cheatMenu.modControls.button.setIcon"></a>
```javascript
tl.cheatMenu.modControls.button.setIcon(String controlId, String | undefined filePath)
```

**Описание:** задаёт путь к файлу иконки кнопки. Передайте `undefined`, чтобы убрать иконку

**Версия:** 34 и выше

**Пример:**

`main.js`:
```javascript
const buttonId = tl.cheatMenu.modControls.add("button");
tl.cheatMenu.modControls.button.setIcon(buttonId, "textures/icon.png");
```

**[⬆ Оглавление](#Table_of_contents)**

--------------------------------------------------------------------------

<a name="tl.cheatMenu.modControls.button.setOnClickListener"></a>
```javascript
tl.cheatMenu.modControls.button.setOnClickListener(String controlId, (() -> void) callback)
```

**Описание:** задаёт callback, который вызывается при нажатии на кнопку

**Версия:** 34 и выше

**Пример:**

`main.js`:
```javascript
const buttonId = tl.cheatMenu.modControls.add("button");
tl.cheatMenu.modControls.button.setTitle(buttonId, "Log click");
tl.cheatMenu.modControls.button.setOnClickListener(buttonId, () => {
    tl.log("Clicked");
});
```

**[⬆ Оглавление](#Table_of_contents)**

--------------------------------------------------------------------------

<a name="tl.cheatMenu.modControls.toggle.setTitle"></a>
```javascript
tl.cheatMenu.modControls.toggle.setTitle(String controlId, String title)
```

**Описание:** задаёт заголовок переключателя

**Версия:** 34 и выше

**Пример:**

`main.js`:
```javascript
const toggleId = tl.cheatMenu.modControls.add("toggle");
tl.cheatMenu.modControls.toggle.setTitle(toggleId, "Infinite mana");
```

**[⬆ Оглавление](#Table_of_contents)**

--------------------------------------------------------------------------

<a name="tl.cheatMenu.modControls.toggle.setVisible"></a>
```javascript
tl.cheatMenu.modControls.toggle.setVisible(String controlId, Boolean visible)
```

**Описание:** задаёт видимость переключателя

**Версия:** 34 и выше

**Пример:**

`main.js`:
```javascript
const toggleId = tl.cheatMenu.modControls.add("toggle");
tl.cheatMenu.modControls.toggle.setVisible(toggleId, false);
```

**[⬆ Оглавление](#Table_of_contents)**

--------------------------------------------------------------------------

<a name="tl.cheatMenu.modControls.toggle.setValue"></a>
```javascript
tl.cheatMenu.modControls.toggle.setValue(String controlId, Boolean value)
```

**Описание:** задаёт текущее значение переключателя

**Версия:** 34 и выше

**Пример:**

`main.js`:
```javascript
const toggleId = tl.cheatMenu.modControls.add("toggle");
tl.cheatMenu.modControls.toggle.setTitle(toggleId, "Infinite mana");
tl.cheatMenu.modControls.toggle.setValue(toggleId, true);
```

**[⬆ Оглавление](#Table_of_contents)**

--------------------------------------------------------------------------

<a name="tl.cheatMenu.modControls.toggle.setOnValueChangeListener"></a>
```javascript
tl.cheatMenu.modControls.toggle.setOnValueChangeListener(String controlId, ((Boolean newValue) -> void) callback)
```

**Описание:** задаёт callback, который вызывается при изменении значения переключателя. Новое значение, переданное в callback, **не** применяется к переключателю автоматически. Для обновления состояния в интерфейсе нужно установить его значение внутри callback

**Версия:** 34 и выше

**Пример:**

`main.js`:
```javascript
const toggleId = tl.cheatMenu.modControls.add("toggle");
tl.cheatMenu.modControls.toggle.setTitle(toggleId, "Infinite mana");
tl.cheatMenu.modControls.toggle.setOnValueChangeListener(toggleId, (newValue) => {
    tl.log(newValue);
    tl.cheatMenu.modControls.toggle.setValue(toggleId, newValue);
});
```

**[⬆ Оглавление](#Table_of_contents)**

--------------------------------------------------------------------------

<a name="tl.cheatMenu.modControls.slider.setTitle"></a>
```javascript
tl.cheatMenu.modControls.slider.setTitle(String controlId, String title)
```

**Описание:** задаёт заголовок ползунка

**Версия:** 34 и выше

**Пример:**

`main.js`:
```javascript
const sliderId = tl.cheatMenu.modControls.add("slider");
tl.cheatMenu.modControls.slider.setTitle(sliderId, "Spawn count");
```

**[⬆ Оглавление](#Table_of_contents)**

--------------------------------------------------------------------------

<a name="tl.cheatMenu.modControls.slider.setVisible"></a>
```javascript
tl.cheatMenu.modControls.slider.setVisible(String controlId, Boolean visible)
```

**Описание:** задаёт видимость ползунка

**Версия:** 34 и выше

**Пример:**

`main.js`:
```javascript
const sliderId = tl.cheatMenu.modControls.add("slider");
tl.cheatMenu.modControls.slider.setVisible(sliderId, false);
```

**[⬆ Оглавление](#Table_of_contents)**

--------------------------------------------------------------------------

<a name="tl.cheatMenu.modControls.slider.setMinimumValue"></a>
```javascript
tl.cheatMenu.modControls.slider.setMinimumValue(String controlId, Int minimumValue)
```

**Описание:** задаёт минимальное значение ползунка

**Версия:** 34 и выше

**Пример:**

`main.js`:
```javascript
const sliderId = tl.cheatMenu.modControls.add("slider");
tl.cheatMenu.modControls.slider.setMinimumValue(sliderId, 10);
```

**[⬆ Оглавление](#Table_of_contents)**

--------------------------------------------------------------------------

<a name="tl.cheatMenu.modControls.slider.setMaximumValue"></a>
```javascript
tl.cheatMenu.modControls.slider.setMaximumValue(String controlId, Int maximumValue)
```

**Описание:** задаёт максимальное значение ползунка

**Версия:** 34 и выше

**Пример:**

`main.js`:
```javascript
const sliderId = tl.cheatMenu.modControls.add("slider");
tl.cheatMenu.modControls.slider.setMaximumValue(sliderId, 100);
```

**[⬆ Оглавление](#Table_of_contents)**

--------------------------------------------------------------------------

<a name="tl.cheatMenu.modControls.slider.setValue"></a>
```javascript
tl.cheatMenu.modControls.slider.setValue(String controlId, Int value)
```

**Описание:** задаёт текущее значение ползунка

**Версия:** 34 и выше

**Пример:**

`main.js`:
```javascript
const sliderId = tl.cheatMenu.modControls.add("slider");
tl.cheatMenu.modControls.slider.setValue(sliderId, 25);
```

**[⬆ Оглавление](#Table_of_contents)**

--------------------------------------------------------------------------

<a name="tl.cheatMenu.modControls.slider.setValueDescription"></a>
```javascript
tl.cheatMenu.modControls.slider.setValueDescription(String controlId, String valueDescription)
```

**Описание:** задаёт текст, отображаемый для текущего значения ползунка

**Версия:** 34 и выше

**Пример:**

`main.js`:
```javascript
const sliderId = tl.cheatMenu.modControls.add("slider");
tl.cheatMenu.modControls.slider.setValueDescription(sliderId, "25 items");
```

**[⬆ Оглавление](#Table_of_contents)**

--------------------------------------------------------------------------

<a name="tl.cheatMenu.modControls.slider.setOnValueChangeListener"></a>
```javascript
tl.cheatMenu.modControls.slider.setOnValueChangeListener(String controlId, ((Int newValue) -> void) callback)
```

**Описание:** задаёт callback, который вызывается при изменении значения ползунка. Новое значение, переданное в callback, **не** применяется к ползунку автоматически. Для обновления состояния интерфейса нужно установить его значение внутри callback

**Версия:** 34 и выше

**Пример:**

`main.js`:
```javascript
const sliderId = tl.cheatMenu.modControls.add("slider");
tl.cheatMenu.modControls.slider.setOnValueChangeListener(sliderId, (newValue) => {
    tl.log(newValue);
    tl.cheatMenu.modControls.slider.setValue(sliderId, newValue);
});
```

**Полный пример:**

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

**[⬆ Оглавление](#Table_of_contents)**

--------------------------------------------------------------------------

<a name="tl.directory.create"></a>
```javascript
tl.directory.create(String directoryPath) -> Boolean
```

**Описание:** создаёт директорию с поддиректориями по указанному пути и возвращает `true`, если создание успешно 

**Версия:** 27 и выше

**Пример:**

`main.js`:
```javascript
tl.directory.create("files/textures");
tl.log(tl.directory.exists("files/textures"));
```

**Содержимое лога:** "true"

**[⬆ Оглавление](#Table_of_contents)**

--------------------------------------------------------------------------

<a name="tl.directory.delete"></a>
```javascript
tl.directory.delete(String directoryPath) -> Boolean
```

**Описание:** удаляет директорию по указанному пути и возвращает `true`, если удаление успешно

**Версия:** 27 и выше

**Пример:**

`main.js`:
```javascript
tl.directory.create("files/textures");
tl.log(tl.directory.delete("files/textures"));
```

**Содержимое лога:** "true"

**[⬆ Оглавление](#Table_of_contents)**

--------------------------------------------------------------------------

<a name="tl.directory.exists"></a>
```javascript
tl.directory.exists(String directoryPath) -> Boolean
```

**Описание:** проверяет наличие директории по указанному пути

**Версия:** 27 и выше

**Пример:**

`main.js`:
```javascript
tl.directory.create("files/textures");
tl.log(tl.directory.exists("files/textures"));
```

**Содержимое лога:** "true"

**[⬆ Оглавление](#Table_of_contents)**

--------------------------------------------------------------------------

<a name="tl.directory.listDirectories"></a>
```javascript
tl.directory.listDirectories(String directoryPath) -> String[]
```

**Описание:** возвращает список директорий по указанному пути

**Версия:** 27 и выше

**Пример:**

`main.js`:
```javascript
tl.directory.create("files/textures/custom");
tl.directory.create("files/sounds");
tl.file.write("files/file.txt", "Hello");
tl.log(tl.directory.listDirectories("files"));
```

**Содержимое лога:** "files/textures","files/sounds"

**[⬆ Оглавление](#Table_of_contents)**

--------------------------------------------------------------------------

<a name="tl.directory.listFiles"></a>
```javascript
tl.directory.listFiles(String directoryPath) -> String[]
```

**Описание:** возвращает список файлов по указанному пути

**Версия:** 27 и выше

**Пример:**

`main.js`:
```javascript
tl.directory.create("files/textures/custom");
tl.directory.create("files/sounds");
tl.file.write("files/file.txt", "Hello");
tl.log(tl.directory.listFiles("files"));
```

**Содержимое лога:** "files/file.txt"

**[⬆ Оглавление](#Table_of_contents)**

--------------------------------------------------------------------------

<a name="tl.path.getName"></a>
```javascript
tl.path.getName(String path) -> String
```

**Описание:** возвращает название файла из переданного пути

**Версия:** 27 и выше

**Пример:**

`main.js`:
```javascript
tl.log(tl.path.getName("files/map_data/info.txt"));
```

**Содержимое лога:** "info.txt"

**[⬆ Оглавление](#Table_of_contents)**

--------------------------------------------------------------------------

<a name="tl.path.getParentPath"></a>
```javascript
tl.path.getParentPath(String path) -> String
```

**Описание:** возвращает путь к родительской директории из переданного пути

**Версия:** 27 и выше

**Пример:**

`main.js`:
```javascript
tl.log(tl.path.getParentPath("files/map_data/info.txt"));
```

**Содержимое лога:** "files/map_data"

**[⬆ Оглавление](#Table_of_contents)**

--------------------------------------------------------------------------

<a name="tl.path.join"></a>
```javascript
tl.path.join(String... paths) -> String
```

**Описание:** объединяет переданные сегменты пути в один путь

**Версия:** 27 и выше

**Пример:**

`main.js`:
```javascript
tl.log(tl.path.join("files", "map_data", "info.txt"));
```

**Содержимое лога:** "files/map_data/info.txt"

**[⬆ Оглавление](#Table_of_contents)**

--------------------------------------------------------------------------

<a name="tl.log"></a>
```javascript
tl.log(Object data)
```

**Описание:** выводит переданный объект в лог

**Версия:** 22 и выше

**Пример:**

`main.js`:
```javascript
tl.log("Привет мир!")
```

**Содержимое лога:** "Привет мир!"

**[⬆ Оглавление](#Table_of_contents)**
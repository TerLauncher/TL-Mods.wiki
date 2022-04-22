Как уже наверное стало понятно, моды пишутся на JavaScript. По умолчанию JavaScript не предоставляет ни методов для работы с Terraria, ни методов для работы с модами. Но все эти методы нужны, иначе толку от JavaScript никакого. В связи с этим TL предоставляет API (набор функций), который позволяет работать с игрой и модами.

Набор доступных функций зависит от версии структуры пака (её можно увидеть и изменить в TL Packer или вручную в поле `packStructureVersion` в `Settings.json` пака). Мы стараемся делать так, чтобы новые версии TL поддерживали работу со всеми версиями структур, чтобы не нужно было переписывать моды после того, как мы изменили часть функций. В идеале, стоит создавать моды под последнюю версию структуры пака на момент создания мода, чтобы получить доступ к наибольшему количеству функций.

Далее будет приведены наборы функций для каждой версии структуры пака:

1. [Версия 22 (тест)](#Version_22)

## <a name="Version_22"></a> Версия 22 (тест)

### <a name="Table_of_contents_22"></a> Оглавление
1. [import.meta.currentDirectory](#import.meta.currentDirectory)
2. [NativeClass](#NativeClass)
3. [tl.info.terrariaVersionName](#tl.info.terrariaVersionName)
4. [tl.info.terrariaVersionCode](#tl.info.terrariaVersionCode)
5. [tl.mod.name](#tl.mod.name)
6. [tl.mod.path](#tl.mod.path)
7. [tl.mod.uuid](#tl.mod.uuid)
8. [tl.mod.packUuid](#tl.mod.packUuid)
9. [tl.mod.packStructureVersion](#tl.mod.packStructureVersion)
10. [tl.translation.add](#tl.translation.add)
11. [tl.file.exists](#tl.file.exists)
12. [tl.file.read](#tl.file.read)
13. [tl.item.registerNew](#tl.item.registerNew)
14. [tl.texture.load](#tl.texture.load)
15. [tl.texture.loadAnimation](#tl.texture.loadAnimation)
16. [tl.cheatMenu.getItemCategories](#tl.cheatMenu.getItemCategories)
17. [tl.cheatMenu.addItemCategory](#tl.cheatMenu.addItemCategory)
18. [tl.cheatMenu.addItemToCategory](#tl.cheatMenu.addItemToCategory)
19. [tl.log](#tl.log)

---

<a name="import.meta.currentDirectory"></a>
```javascript
import.meta.currentDirectory String
```

**Описание:** возвращает путь к папке текущего скрипта.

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

**[⬆ Оглавление](#Table_of_contents_22)**

---

<a name="NativeClass"></a>
```javascript
NativeClass
```

**Описание:** TBD

**Пример:** TBD

**[⬆ Оглавление](#Table_of_contents_22)**

---

<a name="tl.info.terrariaVersionName"></a>
```javascript
tl.info.terrariaVersionName String
```

**Описание:** возвращает строковую версию террарии

**Пример:**

`main.js`:
```javascript
tl.log(tl.info.terrariaVersionName)
```

**Содержимое лога:** "1.4.0.5.2.1"

**[⬆ Оглавление](#Table_of_contents_22)**

---

<a name="tl.info.terrariaVersionCode"></a>
```javascript
tl.info.terrariaVersionCode Integer
```

**Описание:** возвращает целочисленную версию террарии

**Пример:**


`main.js`:
```javascript
tl.log(tl.info.terrariaVersionCode)
```

**Содержимое лога:** 300543

**[⬆ Оглавление](#Table_of_contents_22)**

---

<a name="tl.mod.name"></a>
```javascript
tl.mod.name String
```

**Описание:** TBD

**Пример:** TBD

**[⬆ Оглавление](#Table_of_contents_22)**

---

<a name="tl.mod.path"></a>
```javascript
tl.mod.path String
```

**Описание:** TBD

**Пример:** TBD

**[⬆ Оглавление](#Table_of_contents_22)**

---

<a name="tl.mod.uuid"></a>
```javascript
tl.mod.uuid String
```

**Описание:** TBD

**Пример:** TBD

**[⬆ Оглавление](#Table_of_contents_22)**

---

<a name="tl.mod.packUuid"></a>
```javascript
tl.mod.packUuid String
```

**Описание:** TBD

**Пример:** TBD

**[⬆ Оглавление](#Table_of_contents_22)**

---

<a name="tl.mod.packStructureVersion"></a>
```javascript
tl.mod.packStructureVersion Integer
```

**Описание:** TBD

**Пример:** TBD

**[⬆ Оглавление](#Table_of_contents_22)**

---

<a name="tl.translation.add"></a>
```javascript
tl.translation.add(String languageCode, String jsonContents)
```

**Описание:** TBD

**Пример:** TBD

**[⬆ Оглавление](#Table_of_contents_22)**

---

<a name="tl.file.exists"></a>
```javascript
tl.file.exists(String filePath) -> Boolean
```

**Описание:** TBD

**Пример:** TBD

**[⬆ Оглавление](#Table_of_contents_22)**

---

<a name="tl.file.read"></a>
```javascript
tl.file.read(String filePath) -> String
```

**Описание:** TBD

**Пример:** TBD

**[⬆ Оглавление](#Table_of_contents_22)**

---

<a name="tl.item.registerNew"></a>
```javascript
tl.item.registerNew(String itemName) -> Integer
```

**Описание:** TBD

**Пример:** TBD

**[⬆ Оглавление](#Table_of_contents_22)**

---

<a name="tl.texture.load"></a>
```javascript
tl.texture.load(String filePath) -> NativeObject (Xna Texture2D)
```

**Описание:** TBD

**Пример:** TBD

**[⬆ Оглавление](#Table_of_contents_22)**

---

<a name="tl.texture.loadAnimation"></a>
```javascript
tl.texture.loadAnimation(String filePath, Integer horizontalFramesCount, Integer millisPerFrame) -> NativeObject (Xna Texture2D)
```

**Описание:** TBD

**Пример:** TBD

**[⬆ Оглавление](#Table_of_contents_22)**

---

<a name="tl.cheatMenu.getItemCategories"></a>
```javascript
tl.cheatMenu.getItemCategories() -> String[]
```

**Описание:** возвращает текущий список категорий предметов в чит меню

**Пример:**

`main.js`:
```javascript
tl.log(tl.cheatMenu.getItemCategories())
```

**Содержимое лога:** "all,tile,wall,pick,axe,hammer,armor,melee,summon,magic,ranged,thrown,accessory,wings,shield,mount,expert,potion,fishingPole,questItem,helmet,breastplate,boots,painting,mod,redirected,redirectedAnimated"

**[⬆ Оглавление](#Table_of_contents_22)**

---

<a name="tl.cheatMenu.addItemCategory"></a>
```javascript
tl.cheatMenu.addItemCategory(String categoryName, String iconPath) -> String
```

**Описание:** добавляет в список категорий предметов в чит меню новую категорию и возвращает её имя ("\<mod id>: \<category name>") в списке категорий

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

**[⬆ Оглавление](#Table_of_contents_22)**

---

<a name="tl.cheatMenu.addItemToCategory"></a>
```javascript
tl.cheatMenu.addItemToCategory(String categoryName, int id) -> Boolean
```

**Описание:** добавляет предмет  в заданную категорию предметов в чит меню и возвращает, успешно ли добавление (неуспешно, если категория с заданным именем не найдена)

**Пример:**

`main.js`:
```javascript
let categoryName = tl.cheatMenu.addItemCategory("static category", "textures/static.webp");
tl.cheatMenu.addItemToCategory(categoryName, 10);
tl.cheatMenu.addItemToCategory(categoryName, 201);
```

**[⬆ Оглавление](#Table_of_contents_22)**

---

<a name="tl.log"></a>
```javascript
tl.log(Object data)
```

**Описание:** выводит переданный объект в лог

**Пример:**

`main.js`:
```javascript
tl.log("Привет мир!")
```

**Содержимое лога:** "Привет мир!"

**[⬆ Оглавление](#Table_of_contents_22)**

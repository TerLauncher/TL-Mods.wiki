Первое, что вам нужно сделать, это выбрать программу, в которой вы хотите писать код. По сути, есть два варианта: текстовый редактор или IDE (Интегрированная среда разработки).

### Текстовый редактор ###
* [Notepad++](https://notepad-plus-plus.org/)
* [Sublime Text](https://www.sublimetext.com/)
* [Atom](https://atom.io/)
* [Visual Studio Code](https://code.visualstudio.com/)

### IDE ###
* [Visual Studio](https://visualstudio.microsoft.com/ru/)
* [Webstorm](https://www.jetbrains.com/ru-ru/webstorm/)

Если вы собираетесь писать код на телефоне, хорошим выбором будет - [QuickEdit](https://play.google.com/store/apps/details?id=com.rhmsoft.edit&hl=ru&gl=US)

## Структура мода ##
Весь код пишется в файле с названием main и расширением js - **main.js**

## Дамп и код игры ##
Все классы, функции и поля террарии находятся в [дампе](https://drive.google.com/file/d/1UoeXr4hkPDDAn4YYmK_aV_EEZ7WulFrJ/view?usp=sharing). Без дампа вы ничего не сможете сделать. Если вы собираетесь делать моды, обязательно качайте дамп.

Код игры вы можете скачать [здесь](https://drive.google.com/file/d/196JCbGN4DOrXkMm2HlYp8dSScMfz3SIe/view?usp=sharing) или получить самостоятельно через исполняемый файл игры с помощью любого c# декомпилятора.

### Декомпилятор ###
* [dnSpy](https://github.com/dnSpy/dnSpy/releases/download/v6.1.8/dnSpy-net-win64.zip)
* [ilSpy](https://github.com/icsharpcode/ILSpy/releases)
* [dotPeek](https://www.jetbrains.com/ru-ru/decompiler/)

**Важное примечание** - кодовая база игры достаточно большая и декомпиляция некоторых классов/функций потребляет достаточное количество оперативной памяти.

## Код ##

Моды пишутся на языке JavaScript, в интернете можно найти больше количество туториалов по его основам, например [вот](https://developer.mozilla.org/ru/docs/Web/JavaScript/Guide). Это руководство будет поверхностным, не буду сильно вдаваться в подробности. Моды позволяют получать классы из террарии, вызывать функции из них, хукать функции и получать/менять значения переменных.

Чтобы начать работать с классом его нужно получить, это делается через объект `NativeClass`.  
```js
const Player = new NativeClass("Terraria", "Player");
```
Этот код запишет в переменную Item объект класса Terraria.Item  
Первый аргумент это `Namespace` класса - Путь к классу. Второй аргумент это `Class` - Имя нашего класса. Всю эту информацию можно найти в дампе или в исходном коде игры.  

После того как мы получили класс, мы можем вызывать его статичные/публичные/приватные функции и получать\редактировать статичные/публичные/приватные поля. Статичные функции и поля обозначаются модификатором доступа `static`. Публичные функции и поля обозначаются модификатором доступа `public`. Приватные функции и поля обозначаются модификатором доступа `private`. 

Как работать с полями:
```js
Player.defaultItemGrabRange = 10; // Устанавливаем полю defaultItemGrabRange значение 10
let grabRange = Player.defaultItemGrabRange; // Записываем в переменную grabRange значение из поля defaultItemGrabRange
```

Как работать с функциями:

Для начала нужно получить саму функцию, есть два варианта как это сделать:
```js
const GetClosestRollLuck = Player["float GetClosestRollLuck(int x, int y, int range)"]; // Первый вариант
const GetClosestRollLuck = Player.GetClosestRollLuck; // Второй вариант
```
После получения функции мы можем её вызвать:
```js
let result = GetClosestRollLuck(434, 256, 10);
```
После вызова, результат выполнения функции будет записан в поле `result`

Рекомендуется всегда использовать первый вариант, так как могут быть функции с одинаковым названием но разными аргументами(перегрузка функции). Пример такой функции.
```js
const SetDefaults = Item['void SetDefaults(int Type)'];
const SetDefaults = Item["void SetDefaults(int Type, bool noMatCheck)"];
```
```js
const SetDefaults = Item['void SetDefaults(int Type)']; // Хорошо
const SetDefaults = Item.SetDefaults; // Плохо, такой вариант может привести к сбою игры и заставить игру перестать запускаться
```
Второй способ можно использовать если вы уверены в том что делаете.

**Важное примечание** - если в функции указаны `default` значения, то следует их удалит.
```js
// public static int NewDust(Vector2 Position, int Width, int Height, int Type, float SpeedX = 0f, float SpeedY = 0f, int Alpha = 0, Color newColor = default(Color), float Scale = 1f)
const Dust = new NativeClass('Terraria', 'Dust');

const NewDust = Dust['int NewDust(Vector2 Position, int Width, int Height, int Type, float SpeedX = 0f, float SpeedY = 0f, int Alpha = 0, Color newColor = default(Color), float Scale = 1f)']; // Плохо
const NewDust = Dust['int NewDust(Vector2 Position, int Width, int Height, int Type, float SpeedX, float SpeedY, int Alpha, Color newColor, float Scale)']; // Хорошо
```

### Хуки ###

Хук это функция, которая позволяет изменять поведение других функций, добавлять в них свой код, изменять возвращаемое значение и так далее. Хукать можно любые функции.

Пример мода, который после открытия инвентаря будет телепортировать игрока в случайное место на карте
```js
const Player = new NativeClass("Terraria", "Player");

const ToggleInv = Player["void ToggleInv()"]; // Получаем функцию открытия инвентаря и записываем её в переменную ToggleInv

ToggleInv.hook((original, self) => { // Хукаем полученную функцию ToggleInv, первым аргументом передается оригинальная функция (original), вторым передается instance(instance(self) не передаётся у статичных функций!)
    original(self); // Вызываем оригинальную функцию
    self.TeleportationPotion(); // Вызываем функцию TeleportationPotion которая находится в классе Player
});
```

Пример мода, изменяющий скорострельность Мини-акулы и скорость снарядов
```js
/* Оригинальный код свойств Мини-акулы
else if (type == 98)
{
    useStyle = 5;
    autoReuse = true;
    useAnimation = 8;
    useTime = 8;
    width = 50;
    height = 18;
    shoot = 10;
    useAmmo = AmmoID.Bullet;
    UseSound = SoundID.Item11;
    damage = 6;
    shootSpeed = 7f;
    noMelee = true;
    value = 350000;
    rare = 2;
    ranged = true;
} */

const Item = new NativeClass('Terraria', 'Item');
const ItemID = new NativeClass('Terraria.ID', 'ItemID');
const SetDefaults = Item["void SetDefaults(int Type, bool noMatCheck)"];

SetDefaults.hook((original, self, type, noMatCheck) => {
    original(self, type, noMatCheck);
    if (type == ItemID.Minishark) { // Если предмет это Мини-акула
        self.useTime = 4; // Сколько времени нужно для использования предмета
        self.useAnimation = 4; // Как долго длится анимация предмета
        self.shootSpeed = 10.0; // Как быстро стреляет снаряд
    }
});
```
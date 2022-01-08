# TJS<->JS インターフェース情報

## これはなに？
Web版吉里吉里SDL2はJavascriptとTJSを相互に呼び出せます。必要な機能をJavaScriptで書けます。

TJS側からJavaScriptを呼び出したり、

```js
// TJSコード
global.window = KirikiriEmscriptenInterface.evalJS('window'); // JavaScriptのwindowコンテキスト
global.window.alert('hello world'); //　wrapされ、あたかもTJSのコードのように動作する
```

JavaScriptからTJS式を呼び出したりできます。

```js
// JavaScriptコード
var platformName = Module.evalTJS('System.platformName');// TJSコード
console.log(platformName); // Emscriptenと表示される
```

仕組みとしてはEmscriptenの仕組みを呼び出す吉里吉里プラグインであり、実装は「krkrsdl2/src/plugins/kremscripten.cpp」にあります。


## JavaScript側 インターフェース

### Module.evalTJS

渡された引数をTJS式として評価します。

例:  
```js
Module.evalTJS('Debug.message(\"Hello world from TJS!\")');
```

### Module.getLayerBitmapUInt8Array
LayerまたはBitmapオブジェクトのメモリバッファ内にマップされたUint8Arrayオブジェクトを取得します。
データは、 `HEAP.U8`配列を使用してC++環境内にマップされます。
バッファに書き込む場合は、2番目の引数をtrueにする必要があります。

例:
```js
var buf = Module.getLayerBitmapUInt8Array(layer_object, true);
buf[0] = 0xff;
buf[1] = 0xff;
buf[2] = 0xff;
buf[3] = 0xff;
```

### Module.getStorageUInt8Array

TVPストレージ内のファイルをUint8Arrayオブジェクトとして取得します。
データはコピーされます。C++環境内にはマッピングされません。

例:
```js
var buf = Module.getStorageUInt8Array("file://./data.xp3>in_storage_data.bin");
```

### Module.getStorageString
TVPストレージ内のファイルの文字列を取得します。
2番目の引数はモード文字列です。モード文字列の構文は、たとえば次のようになります。 `Array.load`。

例:
```js
var str = Module.getStorageString("file://./data.xp3>in_storage_data.txt", "");
console.log(str);
```

## TJS側 インターフェース

### KirikiriEmscriptenInterface.evalJS
渡された文字列をJavaScriptとして評価します。

例:
```js
KirikiriEmscriptenInterface.evalJS('console.log(\"Hello world from JS!\")');
```

### KirikiriEmscriptenInterface.evalStorageJS
渡されたストレージをJavaScriptとして評価します。
2番目の引数はモード文字列です。  

例:
```js
KirikiriEmscriptenInterface.evalStorageJS('file://./data.xp3>in_storage_data.js', '');
```

## 型変換について

### JS -> TJS
* boolean -> Integer
* bigint -> Integer
* number -> Real
* string -> String
* function -> wrapped Object
* object -> wrapped Object

### TJS -> JS
* Integer -> BigInt
* Real -> number
* String -> string
* Octet -> mapped Uint8Array
* Object -> wrapped function or object (depending on the result of `lhs instanceof "Function"`) using `Proxy` object

## wrapping objectsについてのメモ

JavaScriptはデストラクタをサポートしていません。<br>
TJSからJavaScriptにオブジェクトを渡すとメモリリークが発生するため、オブジェクトの受け渡しはできるだけ少なくすることをお勧めします。

JavaScriptからTJSへオブジェクトを渡すと、通常どおり適切に参照カウンタが動作し、メモリを回収します。

## TJS->JS wrapped object support

* (`apply`) Call `Object` instanceof `Function`: `x(arg1, arg2)`
* (`construct`) Construct `Object`: `new x(arg1, arg2)`
* (`get`) Get property by string or number: `x["hoge"]` or `x[1]`
* (`set`) Set property by string or number: `x["hoge"] = 1` or `x[1] = 1`
* (`has`) Has property by string or number: `"hoge" in x` or `1 in x`
* (`deleteProperty`) Delete property by string or number: `delete x["hoge"];` or `delete x[1];`
* (`ownKeys`) List properties: `Reflect.ownKeys(x)`

## JS->TJS wrapped object support

* (`FuncCall`, `FuncCallByNum`) Call `object` or `function`: `x(arg1, arg2)`
* (`CreateNew`) Construct `object` or `function`: `new x(arg1, arg2)`
* (`PropGet`, `PropGetByNum`) Get property by string or number: `x["hoge"]` or `x[1]`
* (`PropSet`, `PropSetByNum`) Set property by string or number: `x["hoge"] = 1` or `x[1] = 1`
* (`DeleteMember`, `DeleteMemberByNum`) Delete property by string or number: `delete x["hoge"];` or `delete x[1];`
* (`EnumMembers`) Enumerate properties (not exposed directly in TJS)

## 例外ハンドリングについて
オブジェクトと文字列をスローできます。<br>
現時点では、整数値と実数値をスローすると、未定義の動作が発生します。

JS⇔TJS境界を越えてTJSオブジェクトをスローすると、それらは文字列値に変換されます。<br>
JS⇔TJS境界を越えてJavaScript文字列またはオブジェクト値をスローすると、それらはExceptionクラスのTJSオブジェクト値に変換されます。
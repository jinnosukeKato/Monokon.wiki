このページでは、Arduino言語について少し高レベルな解説を行います

# Arduino言語とは

Arduino言語という表記でこのwikiでは統一していますが、Arduino言語の実態はC++言語です

Arduino IDEでプログラムをビルドすると、自動的に `Arduino.h` というヘッダファイルとリンクが行われます  
この `Arduino.h` はArduinoを操作するための基本的なライブラリとなっていて、普段使う[digitalWrite](https://github.com/jinnosukeKato/Monokon/wiki/%E3%82%88%E3%81%8F%E4%BD%BF%E3%81%86%E9%96%A2%E6%95%B0#digitalwrite)のような関数、`HIGH` 、`LOW` などの定数はこのライブラリに記述されています

# HIGH, LOWの書き換え

`HIGH`, `LOW` はぞれぞれArduinoライブラリ内で `1`, `0` と定義されているので、書き換えることができます

```c++
digitalWrite(5, HIGH);
//     ↓
digitalWrite(5, 1);
```

書き換えることで二次元配列などの可読性が上がる場合があります

# 定数

定数とは、一度しか代入できない[変数](https://github.com/jinnosukeKato/Monokon/wiki/Arduino%E8%A8%80%E8%AA%9E%E3%81%AE%E5%9F%BA%E6%9C%AC%E7%9A%84%E3%81%AA%E6%A7%8B%E6%96%87#%E5%A4%89%E6%95%B0)のことです

例えば7セグメントの点灯パターンなど、プログラム実行中に書き換えることのない変数は、頭に `const` を付けることで、再代入を防ぐことができます

```c++
const int VAL = 0;
VAL = 10; // 再代入のため、エラーが発生する
```

# 配列

配列は、[変数](https://github.com/jinnosukeKato/Monokon/wiki/Arduino%E8%A8%80%E8%AA%9E%E3%81%AE%E5%9F%BA%E6%9C%AC%E7%9A%84%E3%81%AA%E6%A7%8B%E6%96%87#%E5%A4%89%E6%95%B0)を連続的にしたものと考えてください

変数が電車の一車両、配列が電車全体と思ってください

配列には値を複数格納することができます

宣言の際には、型名、配列名、 `[]` の中に配列の長さ(何個値を格納するか)を指定して宣言します

```c++
<型名> <配列名>[<長さ>];
```

宣言と同時に値を代入する場合は長さの指定を省略することもできます

```c++
<型名> <配列名>[];
```

値の代入には通常の変数と同様に `=` を使用します  
`{}` で囲み、 `,` で値を区切ります

```c++
int array[3] = {0, 1, 2};
```

配列内の値がすべて同じ場合はこのように代入することも可能です

```c++
// すべて0の場合
int array[5] = {0};
```

また、宣言と代入を別々に行うこともできます

インデックスを指定することで代入ができますが、**インデックスは0から始まる**ので注意してください

```c++
int array[3];

array[0] = 1;
//    ↑ インデックス
array[1] = 7;
array[2] = 5;
```

値を取り出す際も同じようにインデックスを指定します

```c++
int array[5] = {1, 2, 3, 4, 5};

// 0番目の値を取り出す(値は1)
int first_num_of_array = array[0];
```

## 二次元配列

配列の中に配列を代入をすることもできます

変数を点、配列をx方向のみの一次元と捉えたうえで、配列を値に持つ配列はx-y平面として捉えることができるので、二次元配列と呼びます

宣言規則は通常の配列と同じですが、変数名の後に `[]` を2つつける必要があります

```c++
// 最深部の値の型が int、外側の配列の長さ4、内側の長さ5の二次元配列
int two_dim_array[4][5] = {
    {1, 1, 34, 0, 12},
    {128, 1, 1, 0, 3},
    {0, 134, 2, 5, 0},
    {1, 8, 0, 1, 15}
};
```

二次元配列は [7セグメント](https://github.com/jinnosukeKato/Monokon/wiki/%E3%83%91%E3%83%BC%E3%83%84%E3%81%AB%E3%81%A4%E3%81%84%E3%81%A6#7%E3%82%BB%E3%82%B0%E3%83%A1%E3%83%B3%E3%83%88) や、 [ステッピングモーター](https://github.com/jinnosukeKato/Monokon/wiki/%E3%83%91%E3%83%BC%E3%83%84%E3%81%AB%E3%81%A4%E3%81%84%E3%81%A6#%E3%82%B9%E3%83%86%E3%83%83%E3%83%94%E3%83%B3%E3%82%B0%E3%83%A2%E3%83%BC%E3%82%BF%E3%83%BC) の表示・回転パターンを表現するためによく使用します

# for-each文

for-each文は [for文](https://github.com/jinnosukeKato/Monokon/wiki/Arduino%E8%A8%80%E8%AA%9E%E3%81%AE%E5%9F%BA%E6%9C%AC%E7%9A%84%E3%81%AA%E6%A7%8B%E6%96%87#for%E6%96%87) を拡張した構文です

配列の要素をひとつづつ取り出して、その値を処理したいときに使用します

```c++
for(<配列の値型> <内部変数名>: <配列名>) {
    // 処理
}
```

通常の [for文](https://github.com/jinnosukeKato/Monokon/wiki/Arduino%E8%A8%80%E8%AA%9E%E3%81%AE%E5%9F%BA%E6%9C%AC%E7%9A%84%E3%81%AA%E6%A7%8B%E6%96%87#for%E6%96%87) でそのような処理を記述する場合、以下の例のように、配列の長さを事前に知っている必要があります

```c++
int length = 5;
int array[length] = {0, 1, 2, 3, 4};

for(int i = 0; i < length; i++) {
    // iがlengthを超えた場合バグが発生する
    tone(4, array[i] * 100);
    delay(1000);
    noTone(4);
}
```

上の例を for-each文を利用して記述した例を下に示します

```c++
int length = 5;
// lengthはここしか使用しない
int array[length] = {0, 1, 2, 3, 4};

for(int i: array) {
    tone(4, array[i] * 100);
    delay(1000);
    noTone(4);
}
```
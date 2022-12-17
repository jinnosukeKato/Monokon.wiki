このページではArduino言語の構文について、基本的な部分を解説します

# [setup()](https://www.arduino.cc/reference/en/language/structure/sketch/setup/) 

この関数はプログラムが実行されたあとに**一度だけ**呼び出されます

この関数の中には [`pinMode`](https://github.com/jinnosukeKato/Monokon/wiki/%E3%82%88%E3%81%8F%E4%BD%BF%E3%81%86%E9%96%A2%E6%95%B0#pinmode) 
など最初に一度だけ行えばよい処理を記述します

## サンプルコード

2番ピンをアウトプットとして指定する

```c++
void setup() {
    pinMode(2, OUTPUT);
}
```

# [loop()](https://www.arduino.cc/reference/en/language/structure/sketch/loop/)

この関数は 
[`setup()`](https://github.com/jinnosukeKato/Monokon/wiki/Arduino%E8%A8%80%E8%AA%9E%E3%81%AE%E6%A7%8B%E6%96%87%E3%81%AB%E3%81%A4%E3%81%84%E3%81%A6#setup) 
が呼び出された後に名前の通り**繰り返し**実行されます

プログラムの主な処理内容はこの関数の中に記述します

## サンプルコード

1秒おきに4番ピンに接続されたブザーを鳴らす

```c++
void loop() {
    tone(4, 440);
    delay(1000);
    noTone(4);
    delay(1000);
}
```

***

# 変数

変数とは、値を格納できる箱のようなものです

## 宣言
Arduino言語では以下のようにして変数を宣言します

```
<型> <任意の変数名>;
```

具体的には以下のようになります

```c++
// int型のvariableという変数を宣言する
int variable;
```

同一の型であれば複数の変数を同時に宣言することも可能です

```c++
// int型の first, second, third の3つの変数を一行で宣言する
int first, second, third;
```

## 型

変数の宣言時に指定する型によって格納可能な値の大きさが変わります  
もっともよく使う `int` 型には-2の15乗から+2の15乗-1まで格納することができます

ものコンでは、整数を格納できる `int` や、真偽値を格納できる `boolean` をよく使います

`int` や `boolean` 以外にも様々な型がArduino言語には存在します  
[公式リファレンスの型一覧](https://www.arduino.cc/reference/en#data-types)  
これらの型はケースバイケースで使い分けます

## 値の代入

変数には `=` を用いて値を格納することができます   
変数に値を格納することを、**代入**といいます

```c++
// int型の変数variableに1を代入する
int variable;

variable = 1;
```

また、変数の宣言と同時に値を代入することもできます

```c++
// int型のvarという変数を宣言し、1を代入
int var = 1;
```

## 変数を用いた演算

変数は式の一部に用いることができます

```c++
int one = 1;
int two = 2;

// oneとtwoの足し算の結果をsumに代入
int sum = one + two;
```

***

# if文

与えられた条件によって処理内容を変える文です

`else if` 句によって一つ目の条件に合致しない場合、別の条件を与えて分岐させることもできます  
`else if` 句は複数回連続して記述することが可能です

また、`else` 句によってどの条件にも合致しない場合の処理を記述することもできます

条件に使うことのできる比較演算子の一覧です

| 比較演算子 | 例     | 意味             | 
| ---------- | ------ | ---------------- | 
| ==         | a == b | aとbが等しい     | 
| !=         | a != b | aとbが等しくない | 
| <          | a < b  | aはb未満         | 
| >          | a > b  | aはbより大きい   | 
| <=         | a <= b | aはb以下         | 
| >=         | a >= b | aはb以上         | 

複数の条件を論理演算子によって組み合わせることもできます

| 論理演算子   | 例               | 意味 | 
| ------------ | ---------------- | ---- | 
| !            | !a               | NOT  | 
| &&           | a && b           | AND  | 
| &#124;&#124; | a &#124;&#124; b | OR   | 

また、条件は `()` でくくることができます

## サンプルコード

```c++
if (a == b) {
    // aがbと等しい場合の処理
} else if (a < b) {
    // aがbと等しくないかつ、aがbより小さい場合の処理
} else if (a != 42) {
    // aがbと等しくないかつ、aがbより小さくなく、aが42ではない場合の処理
}else {
    // 上の3つの条件すべてに当てはまらない場合の処理
}

if (a == b && a != c) {
    // aがbと等しいかつ、 aがcと等しくない場合の処理
}

if (!(a < b)) {
    // aがb未満でない場合の処理
}
```

# switch文

与えられた変数がどの値かによって処理を変える文です

[`if` 文](https://github.com/jinnosukeKato/Monokon/wiki/Arduino%E8%A8%80%E8%AA%9E%E3%81%AE%E6%A7%8B%E6%96%87%E3%81%AB%E3%81%A4%E3%81%84%E3%81%A6#if%E6%96%87) 
と違う点は、 
[`if` 文](https://github.com/jinnosukeKato/Monokon/wiki/Arduino%E8%A8%80%E8%AA%9E%E3%81%AE%E6%A7%8B%E6%96%87%E3%81%AB%E3%81%A4%E3%81%84%E3%81%A6#if%E6%96%87) 
は条件で分岐するのに対し、 `switch` 文 は一つの変数がどの値かという点のみで処理を分岐します

`case` 句の後に分岐させる場合の定数を書きます

処理の終わりには必ず `break` 文を書きます  
`break` 文がない場合、次の `break` 文までに記述されている処理すべてが行われます

`default` 句の後にはどの条件にも当てはまらない場合に実行される内容を書きます

## サンプルコード

```c++
int x = 1;

switch(x) {
    case 1:
        // xが1の時の処理
        break;
    case 2:
        // xが2の時の処理
        break;
    case 3:
    case 4:
        // x が3か4の時の処理
        break;
    default:
        // どの条件にも当てはまらないときの処理
        break;
}
```
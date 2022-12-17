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
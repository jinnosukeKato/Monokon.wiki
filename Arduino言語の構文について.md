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
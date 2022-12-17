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

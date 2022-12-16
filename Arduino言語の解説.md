このページではArduino言語について、構文やよく使用する関数の説明、解説を行います

# Arduino言語とは

Arduino言語の実態はC++です

ですので、授業等で習う内容を生かしてプログラムを記述することができます

## よく使用する関数

ものコンでよく使用する関数について解説します

[Arduino公式リファレンス](https://www.arduino.cc/reference/en/) も併せて読むことを推奨します

また、インターネット上に日本語リファレンスも散見されますが、情報が古いことが多いので気を付けるようにしてください

## [pinMode](https://www.arduino.cc/reference/en/language/functions/digital-io/pinmode/)

指定したピンをインプットもしくはアウトプットとして設定する関数です

入力を読み取る場合(スイッチやセンサー)にはインプットを、出力を行う場合にはアウトプットを指定してください

### 注意すべき点

`pinMode` 関数を使用しない場合でもプログラムが動作することがありますが、 `pinMode` 関数は内部インピーダンスを用途に合わせて切り替えているので、
なるべく指定するようにしてください

### サンプルコード

```c++
pinMode(<ピン番号>, INPUT); // インプットに指定
pinMode(<ピン番号>, OUTPUT); // アウトプットに指定

// for-each文を用いた効率的な指定方法
const int output_pins[] = {11, 12, 13, 14, 15};

for(int i : output_pins) {
    pinMode(i, OUTPUT);
}
```

## [digitalWrite](https://www.arduino.cc/reference/en/language/functions/digital-io/digitalwrite/)

ピンに対してデジタル出力(LOW, HIGH)を行う関数です

### 注意すべき点

一度HIGHを出力したピンはLOWを出力するまでHIGHが出力されつづけます

意図しないピンがHIGHになり続け、意図しない部品が動作することが多々あるので気を付けましょう

### サンプルコード

```c++
digitalWrite(<ピン番号>, HIGH); // HIGHを出力
digitalWrite(<ピン番号>, LOW); // LOWを出力

// 5番ピンを使用したクロック動作
int clock_pin = 5;

digitalWrite(clock_pin, HIGH);
delay(5);
digitalWrite(clock_pin, LOW);
```

## [delay](https://www.arduino.cc/reference/en/language/functions/time/delay/)

指定したミリ秒の間、プログラム全体の動作を停止させる関数です

### 注意すべき点

プログラム全体が停止することに留意してください

例えば、待ち時間になにかしらの動作をさせたいにも関わらず、 `delay(1000)` などとすると、意図しない動作になってしまうことが多いです

### サンプルコード

```c++
delay(<停止させたい秒数>);

// 4番に接続されたブザーを440Hzで1000ms鳴らす
int buzzer_pin = 4;
int frequency = 440;

tone(buzzer_pin, frequency);
delay(1000);
noTone(buzzer_pin);
```

## [テンプレート]()

### 注意すべき点

### サンプルコード

```c++

```
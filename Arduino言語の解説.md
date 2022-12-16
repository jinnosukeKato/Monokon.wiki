このページではArduino言語について、構文やよく使用する関数の説明、解説を行います

# Arduino言語とは

Arduino言語の実態はC++です

ですので、授業等で習う内容を生かしてプログラムを記述することができます

***

## よく使用する関数

ものコンでよく使用する関数について解説します

[Arduino公式リファレンス](https://www.arduino.cc/reference/en/) も併せて読むことを推奨します

また、インターネット上に日本語リファレンスも散見されますが、情報が古いことが多いので気を付けるようにしてください

## [pinMode](https://www.arduino.cc/reference/en/language/functions/digital-io/pinmode/)

指定したピンをインプットもしくはアウトプットとして設定します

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

ピンに対してデジタル出力(LOW, HIGH)を行います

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

指定したミリ秒の間、プログラム全体の動作を停止させます

### 注意すべき点

プログラム全体が停止することに留意してください

例えば、待ち時間になにかしらの動作をさせたいにも関わらず、 `delay(1000)` などとすると、意図しない動作になってしまうことが多いです

### サンプルコード

```c++
delay(<停止させたいミリ秒数>);

// 4番に接続されたブザーを440Hzで1000ms鳴らす
int buzzer_pin = 4;
int frequency = 440;

tone(buzzer_pin, frequency);
delay(1000);
noTone(buzzer_pin);
```

## [digitalRead](https://www.arduino.cc/reference/en/language/functions/digital-io/digitalread/)

指定したピンをデジタル値で読み取ります

### 注意すべき点

読み取った値は `HIGH`, `LOW` として返ってきますが、booleanに代入可能です

入力基板によってプルアップ、プルダウンが違う場合があるので基盤を実際に確認をしてください

### サンプルコード

```c++
digitalRead(<ピン番号>);

// if文を使って22番ピンの値で分岐処理
if(digitalRead(22) == HIGH) {
    tone(4, 440, 1000);
}

// スマートな記法(動作は上と同じ)
if(digitalRead(22)) {
    tone(4, 440, 1000);
}

// 変数に値を代入
boolean value = digitalRead(22);
```

## [analogRead](https://www.arduino.cc/reference/en/language/functions/analog-io/analogread/)

指定したピンをアナログ値で読み取ります

### 注意すべき点

返り値は最大10bitsの値です

2^10は1024なので0~1023の整数値が返ってきます

この関数で値を読み取ることができるのは `A0` などの　`A` から始まるピン番号のピンのみです

また、番号は `A0` のように `A` を含めて指定してください

### サンプルコード

```c++
analogRead(<ピン番号>);

// A0の値で周波数を変更
int value = analogRead(A0);

if(value <= 500) {
    tone(4, 200, 1000);
} else if(value <= 524) {
    tone(4, 400, 1000);
} else {
    tone(4, 800, 1000);
}
```

## [テンプレート]()

### 注意すべき点

### サンプルコード

```c++

```
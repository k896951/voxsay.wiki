# Welcome to the voxsay wiki!

update: 2024-03-03

## voxsayとは？

以下の音声合成製品を利用して発声と歌唱の音声データを再生/保存するWindows用のCUIクライアントです。
* VOICEVOX
* VOICEVOX Nemo
* COEIROINK, COEIROINK ver2
* LMROID
* SHAREVOX
* ITVOICE

音声合成製品の REST API を呼び出して音声データを取得します。
歌唱は VOICEVOX の歌唱APIを利用します。そのため歌唱で使えるのは現状VOICEVOXのみです。

voxsayコマンドはコマンドプロンプトから使用します。
以降の例はフォルダ F:\sandbox\voxsay にvoxsay.exeをコピーしコマンドプロンプトのカレントフォルダをこのフォルダにします。、
指定するオプションの説明は後述します。

## トークモード

### 利用可能な製品一覧取得

ローカルで稼働している製品一覧を確認します。利用可能な状態の音声合成製品の一覧が表示されます。
```
f:\sandbox>voxsay -prodlist
product: sapi
product: sharevox
product: voicevox
product: coeiroinkv2

f:\sandbox>
```
### 利用可能な話者一覧取得

SHAREVOXの話者一覧を確認します。

```
f:\sandbox>voxsay -prod sharevox -list
index: 0,  speaker:小春音アミ（ノーマル）
index: 1,  speaker:小春音アミ（喜び）
index: 2,  speaker:小春音アミ（怒り）
index: 3,  speaker:小春音アミ（悲しみ）
index: 4,  speaker:つくよみちゃん（おしとやか）
index: 5,  speaker:白痴ー/黒聡鵜月（虚偽）
index: 6,  speaker:Yくん/開発者（ノーマル）
index: 7,  speaker:小春音アミ（ノーマルv2）
index: 8,  speaker:小春音アミ（喜びv2）
index: 9,  speaker:小春音アミ（怒りv2）
index: 10,  speaker:小春音アミ（悲しみv2）
index: 11,  speaker:つくよみちゃん（おしとやかv2）
index: 12,  speaker:Yくん/開発者（ノーマルv2）
index: 13,  speaker:白痴ー/黒聡鵜月（虚偽v2）
index: 14,  speaker:小春音アミ（ノーマルv3）
index: 15,  speaker:小春音アミ（喜びv3）
index: 16,  speaker:小春音アミ（怒りv3）
index: 17,  speaker:小春音アミ（悲しみv3）
index: 18,  speaker:つくよみちゃん（おしとやかv3）
index: 19,  speaker:Yくん/開発者（ノーマルv3）
index: 20,  speaker:白痴ー/黒聡鵜月（虚偽v3）
index: 21,  speaker:らごぱすブラック（ノーマル）
index: 22,  speaker:らごぱすホワイト（ノーマル）
index: 23,  speaker:風花ゆき（ノーマル）
index: 24,  speaker:安倍広葉（ノーマル）
index: 25,  speaker:鈴乃（ノーマル）

f:\sandbox>
```

### 指定のテキストを発声させる

鈴乃（ノーマル）に呟いてもらいます。
```
f:\sandbox>voxsay -prod sharevox -index 25 -t 早く寝てください！

f:\sandbox>
```

音量が大きい気がしたので下げます。
```
f:\sandbox>voxsay -prod sharevox -index 25 -volume 0.5 -t 早く寝てください！

f:\sandbox>
```
### トークのオプション

オプション -renderingmode talk はデフォルトで指定されています。

指定例
```
voxsay -devlist
voxsay -prodlist
voxsay <-prod TTS> [Options1] -list
voxsay <-prod TTS> [Options1] [-save FILENAME] <-index N> [Options2] -t  TALKTEXT
voxsay <-prod TTS> [Options1] [-save FILENAME] <-index N> [Options2] [-mf|-sf] TEXTFILE
```
options
```
-devlist              : List playback device.
-prodlist             : List available local TTS products.
-renderingmode talk   : Select talk rendering mode. *default is "talk".
-prod TTS             : Select tts product. TTS := <sapi | voicevox | voicevoxnemo | coeiroink | coeiroinkv2 | lmroid | sharevox | itvoice>
-list                 : List speakers for a given product.
-save FILENAME        : Save audio with specified file name.
                        Example: -save Hellow  -> Output audio to file "Hellow.wav".
                        Note: No audio playback with this option.
-index N              : specify the speaker index.
                        Example: -index 4 -> use speaker index number 4.
-t TalkText           : TalkText to output in tts.
                        Example : -t Hellow world! -> say "Hello world!"
-mf TEXTFILE          : Output the contents of TEXTFILE in tts.
                        Example : -mf comment.txt -> say all the contents of comment.txt.
-sf TEXTFILE          : Output the contents of TEXTFILE in tts.
                        Example : -sf comment.txt -> say the contents of comment.txt by line.

-samplingrate Hz      : Change audio sampling rate. Default is 44100 (44.1kHz).
                        Example : -samplingrate 8000 -> Change the sampling rate to 8kHz.
                        Note: Quantization bit number is 16bit only.
-outputdevice DEV     : Change playback device.
                        Example: -outputdevice "OUT(UA-4FX)" -> Output audio to device "OUT(UA-4FX)"
```
Options1
````
-host                 : Host name of TTS service running.
-port                 : Port number of TTS service running.
````
Options2
````
-outputdevice DEV     : Change playback device.
                        Example: -outputdevice "OUT(UA-4FX)" -> Output audio to device "OUT(UA-4FX)"

-samplingrate Hz      : Change audio sampling rate. Default is 44100 (44.1kHz).
                        Example : -samplingrate 8000 -> Change the sampling rate to 8kHz.
                        Note: Quantization bit number is 16bit only.

-speed P              : specify the speedScale.        Default: 1    Range:  0.5  .. 2    Step: 0.01
                                                       Default: 100  Range:  0    .. 100  Step: 1.00 * sapi
-pitch P              : specify the pitchScale.        Default: 0    Range: -0.15 .. 0.15 Step: 0.01
-intonation P         : specify the intonationScale.   Default: 1    Range:  0    .. 2    Step: 0.01
-volume P             : specify the volumeScale.       Default: 1    Range:  0    .. 2    Step: 0.01
                                                       Default: 0    Range: -10   .. 10   Step: 1.00 * sapi
-prephonemelength P   : specify the prephonemelength.  Default: 0.1  Range:  0    .. 1.5  Step: 0.01
-postphonemelength P  : specify the postphonemelength. Default: 0.1  Range:  0    .. 1.5  Step: 0.01
````

## 歌唱モード

オプション -prod voicevox, -renderingmode sing, を指定すると VOICEVOX 0.16.1 で利用可能になった歌唱APIを使って歌わせることができます。

### 利用可能な話者一覧取得

話者一覧でインデクスを確認します。-renderingmode talk の時と番号が異なるので注意してください。

```
f:\sandbox>voxsay -prod voicevox -renderingmode sing -list
index: 3000,  speaker:四国めたん（あまあま）
index: 3001,  speaker:ずんだもん（あまあま）
index: 3002,  speaker:四国めたん（ノーマル）
index: 3003,  speaker:ずんだもん（ノーマル）
index: 3004,  speaker:四国めたん（セクシー）
index: 3005,  speaker:ずんだもん（セクシー）
index: 3006,  speaker:四国めたん（ツンツン）
index: 3007,  speaker:ずんだもん（ツンツン）
index: 3008,  speaker:春日部つむぎ（ノーマル）
index: 3009,  speaker:波音リツ（ノーマル）
index: 3010,  speaker:雨晴はう（ノーマル）
index: 6000,  speaker:波音リツ（ノーマル）

f:\sandbox>
```


### 指定のMMLで歌唱させる

春日部つむぎにドレミファソラシドを歌ってもらいましょう。
```
f:\sandbox>voxsay -prod voicevox -renderingmode sing -index 3008 -t O4CDEFGABO5C

f:\sandbox>
```
歌詞の後にコロン(:)で音符を続けると、歌詞を割当てて歌唱させることができます。
```
f:\sandbox>voxsay -prod voicevox -renderingmode sing -index 3008 -t かしをわりあてる:O4CDEFGABO5C

f:\sandbox>
```
長すぎて対応が取れなくなる？カンマで区切って整形する事が出来ます。
```
f:\sandbox>voxsay -prod voicevox -renderingmode sing -index 3008 -t O4, かしを:CDE, わりあてる:FGABO5C

f:\sandbox>
```
### 歌唱のオプション

オプション -renderingmode sing を指定するとMMLを入力して歌唱します。
指定例
```
voxsay -devlist
voxsay <-renderingmode sing> [Options1] -list
voxsay <-renderingmode sing> [Options1] [-save FILENAME] <-index N> [Options2] -t  TALKTEXT
voxsay <-renderingmode sing> [Options1] [-save FILENAME] <-index N> [Options2] [ -mf | -sf ] TEXTFILE
```
options
```
-renderingmode sing   : Select sing rendering mode.
-list                 : List singers for a given product.
-save FILENAME        : Save audio with specified file name.
                        Example: -save Hellow  -> Output audio to file "Hellow.wav".
                        Note: No audio playback with this option.
-index N              : specify the singer index.
                        Example: -index 3003 -> use singer index number 3003.
-t MMLtext            : MMLtext to output in VOICEVOX.
                        Example : -t CDEF -> sing "Do Re Mi Fa"
-mf MMLTEXTFILE       : Output the contents of MMLTEXTFILE in VOICEVOX.
                        Example : -mf comment.txt -> sing the contents of the comment.txt.
-sf MMLTEXTFILE       : Output the contents of MMLTEXTFILE in VOICEVOX.
                        Example : -sf comment.txt -> sing the contents of comment.txt by line.
```
Options1
````
-host                 : Host name of TTS service running.
-port                 : Port number of TTS service running.
````
Options2
````
-outputdevice DEV     : Change playback device.
                        Example: -outputdevice "OUT(UA-4FX)" -> Output audio to device "OUT(UA-4FX)"
-samplingrate Hz      : Change audio sampling rate. Default is 44100 (44.1kHz).
                        Example : -samplingrate 8000 -> Change the sampling rate to 8kHz.
                        Note: Quantization bit number is 16bit only.
-volume P             : specify the volumeScale. Default: 1 Range:0 .. 2 Step: 0.01
````
### MML説明

MMLライクな記述で楽譜を与えます。

-t オプションで MMLを指定、-mf,-sfオプションでMMLを記述したUTF-8エンコーディングのテキストファイルを指定する事で歌唱が可能になります。ただし正確な実装ではありません。それらしいように仕上げただけです。

| 指定値       | 説明                         |
|--------------|------------------------------|
| tempo_range  | 範囲は 30～800               |
| octave_range | 範囲は 0～9                  |
| key_range    | 範囲は 0～127                |
| len          | "1", "1." , "2", "2." , "4", "4." , "8", "8." , "16", "16." , "32", "32." , "64", "64." , "128", "128."  |
| style        | 1→スタイル1、2→スタイル2   |

| マクロ                  | 説明                                                                 | 指定例                        |
|-------------------------|----------------------------------------------------------------------|-------------------------------|
| T&lt;tempo_range&gt;    | テンポを指定。                                                       | T60 → テンポ(BPM)に60を指定。　規定値はT120 |
| O&lt;octave_range&gt;   | オクターブ指定。                                                     | O5 → オクターブを5に指定。　規定値はO4 |
| &gt;                    | オクターブを1つ上げる。                                              |    |
| &lt;                    | オクターブを1つ下げる。                                              |    |
| L&lt;len&gt;            | 休符・音符の既定長さ指定。                                           | L8→音符・休符の既定長さを8分音符・休符に設定。　規定値はL4 |
| R[len]                  | 休符。長さ省略時はマクロ"L"で指定した長さを適用する。                | R4→4分休符の指定 |
| N&lt;key_range&gt;      | 再生するキー。再生時の長さはマクロ"L"で指定した長さを適用する。      | N60 → O4C と同じ |
| S&lt;style&gt;          | 音符書式を変更する。                                                 | S2 → 音符書式をスタイル2に設定。　規定値はS1 |
|  **マクロ(スタイル1)** |  **説明**                                                            |  **指定例**      |
| C[len][#]               | 音符。ドに対応。"#"を付けると半音上げ。長さ省略時はマクロ"L"で指定した長さを適用する。                        | C →ドを指定  |
| D[len][#-]              | 音符。レに対応。"#"を付けると半音上げ。"-"を付けると半音下げ。長さ省略時はマクロ"L"で指定した長さを適用する。 | D. →レの付点音符を指定  |
| E[len][-]               | 音符。ミに対応。"-"を付けると半音下げ。長さ省略時はマクロ"L"で指定した長さを適用する。                        | E8 →ミの8分音符を指定  |
| F[len][#]               | 音符。ファに対応。"#"を付けると半音上げ。長さ省略時はマクロ"L"で指定した長さを適用する。                      | F4. →ファの付点4分音符を指定  |
| G[len][#-]              | 音符。ソに対応。"#"を付けると半音上げ。"-"を付けると半音下げ。長さ省略時はマクロ"L"で指定した長さを適用する。 | G# →ソの半音上げを指定  |
| A[len][#-]              | 音符。ラに対応。"#"を付けると半音上げ。"-"を付けると半音下げ。長さ省略時はマクロ"L"で指定した長さを適用する。 | A16.# →ラの半音上げで付点16分音符を指定  |
| B[len][-]               | 音符。シに対応。"-"を付けると半音下げ。長さ省略時はマクロ"L"で指定した長さを適用する。                        | B.- →シの半音下げ付点音符を指定  |
|  **マクロ(スタイル2)** | **説明**                                                             | **指定例**     |
| C[#][octave_range][.]   | 音符。ドに対応。"#"を付けると半音上げ。長さはマクロ"L"で指定した長さを適用する。                        | C →ドを指定  |
| D[#-][octave_range][.]  | 音符。レに対応。"#"を付けると半音上げ。"-"を付けると半音下げ。長さはマクロ"L"で指定した長さを適用する。 | D. →レの付点音符を指定  |
| E[-][octave_range][.]   | 音符。ミに対応。"-"を付けると半音下げ。長さはマクロ"L"で指定した長さを適用する。                        | E7 →オクターブ7のミを指定  |
| F[#][octave_range][.]   | 音符。ファに対応。"#"を付けると半音上げ。長さはマクロ"L"で指定した長さを適用する。                      | F4. → オクターブ4のファの付点音符を指定  |
| G[#-][octave_range][.]  | 音符。ソに対応。"-"を付けると半音下げ。長さはマクロ"L"で指定した長さを適用する。                        | G# →ソの半音上げを指定  |
| A[#-][octave_range][.]  | 音符。ラに対応。"#"を付けると半音上げ。"-"を付けると半音下げ。長さはマクロ"L"で指定した長さを適用する。 | A#6. →オクターブ6のラの半音上げで付点音符を指定  |
| B[-][octave_range][.]   | 音符。シに対応。"-"を付けると半音下げ。長さはマクロ"L"で指定した長さを適用する。                        | B-. →シの半音下げ付点音符を指定  |

### 歌詞の割り当て

音符の出現順にひらがなもしくはカタカナを割り当てます。漢字や英数字はダメです。
```
f:\sandbox>voxsay -prod voicevox -renderingmode sing -index 3008 -t かしをわりあてる:O4CDEFGABO5C

f:\sandbox>
```

| 歌詞    | 音符  |
|--------|--------|
| か      | C     |
| し      | D     |
| を      | E     |
| わ      | F     |
| り      | G     |
| あ      | A     |
| て      | B     |
| る      | C ※1オクターブ上  |


音符を歌詞で分割できます。

以下のファイルをUTF-8エンコーディングで作成して保存します。
SampleMML.txt
```
T96O4L4
あるはれた:ADE8F8G,ひるさがり:ADE8F8G,いちばえ:ADAA8,つづくみち:G8FG8G8AR
にばしゃあが:ADE8F8G,ごとごぉと:ADE8F8G,えだまめを:ADAA8,のせていく:G8FE8E8DR
```

このファイルを -mf オプションで指定します。
```
f:\sandbox>voxsay -prod voicevox -renderingmode sing -index 3008 -mf SampleMML.txt

f:\sandbox>
```
"えだまめを:ADAA8" のMML部分は4つの音符なのに対して5文字の歌詞"えだまめを"を割り当てようとしています。そのため"を"が歌唱対象になりません。

| 歌詞    | 音符  |
|--------|--------|
| え      | A     |
| だ      | D     |
| ま      | A     |
| め      | A8    |
| を      | 音符が無い     |

SampleMML.txtを以下の様に書き換えます。

SampleMML.txt
```
T96O4L4
あるはれた:ADE8F8G,ひるさがり:ADE8F8G,いちばえ:ADAA8,つづくみち:G8FG8G8AR
にばしゃあが:ADE8F8G,ごとごぉと:ADE8F8G,えだ(まめ)を:ADAA8,のせていく:G8FE8E8DR
```

このファイルを -mf オプションで指定します。
```
f:\sandbox>voxsay -prod voicevox -renderingmode sing -index 3008 -mf SampleMML.txt

f:\sandbox>
```
"えだまめを:ADAA8" の"ま"に対応する3回目のAを2つに分割して"えだまめを:ADA8A8A8"に変換されます。そのため"を"も歌唱対象になります。

| 歌詞    | 音符  |
|--------|--------|
| え      | A     |
| だ      | D     |
| ま      | A8    |
| め      | A8    |
| を      | A8    |


## -save,-mf,-sfオプションの組み合わせ

テキストファイルを使う場合、
<br/>-mf オプションを使うとファイル内容すべてを一度に処理します。-save オプションを指定した場合1つのwsvファイルを保存します。
<br/>-sf オプションを使うとファイル内容を1行ずつ処理します。-save オプションを指定した場合ファイルの行数に従ってwsvファイルが保存されます。

歌唱時に -sf オプションを使うと、歌唱しない行はスキップされるので、
```
voxsay -prod voicevox -renderingmode sing -save sample.wav -sf SampleMML.txt
```
を実行すると、1行目がスキップされるので sample_000002.wav, sample_000003.wav が保存されます。

```
-save sample.wav -t text       : Output sample.wav
-save sample.wav -mf textfile  : Output sample.wav
-save sample.wav -sf textfile  : Output sample_000001.wav, sample_000002.wav, …　Outputs a wav file for the number of lines in the textfile.
```
## 標準入力
-mf,-sfオプションのファイル名に "-" を指定すると、標準入力からテキストを入力します。
```
type SampleTalk.txt | voxsay -prod voicevox -index 3 -mf -
type SampleTalk.txt | voxsay -prod voicevox -index 3 -sf -
```



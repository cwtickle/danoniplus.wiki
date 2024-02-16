**[English](https://github.com/cwtickle/danoniplus-docs/wiki/tips-0016-custom-key-abbreviation) | Japanese**

[← Tips Indexに戻る](./tips-index)
# カスタムキーの省略形記法
- カスタムキー定義では正確に定義すれば正しく反映されますが、何度も同じ定義を書かなくて済むように省略形記法があります。

## 1. 他のパターンを引用
### 1-1. `(キー数)_(パターン番号-1)`
#### 使用できるカスタム定義変数
- **keyNameX, minWidthX, appendX を除く全て**

#### 利用例1: 同じキーのパターンを丸ごと引用
- キーコンフィグのみが変更されているパターン違いでは、ほとんどの設定が同じことが多いです。
- パターン1の設定を流用する設定として`(対象キー)_0`という設定が多くの場所で使えます。
<pre>
|chara9g=left,down,up,right,sleft,sdown,sup,sright,space$<b>left,down,up,right,sleft,sdown,sup,sright,space</b>|
-> |chara9g=left,down,up,right,sleft,sdown,sup,sright,space$<b>9g_0</b>|
</pre>

#### 利用例2: 異なるキーのパターンを引用して新たな設定を追加
- 10keyは9Akeyにスペースが増えたキーのため、9Akeyの設定をそのまま引用している例です。
- 他のキーの定義を引用するときは、定義より先にそのキーが定義済みである必要があります。
<pre>
|chara10=<b>left,down,up,right,space,sleft,sdown,sup,sright</b>,sspace|
-> |chara10=<b>9A_0</b>,sspace|

|scroll10=Cross::<b>1,1,-1,-1,-1,-1,-1,1,1</b>,1/Split::<b>1,1,1,1,-1,-1,-1,-1,-1</b>,-1/Alternate::<b>1,-1,1,-1,1,-1,1,-1,1</b>,-1|
-> |scroll10=Cross::<b>9A_0</b>,1/Split::<b>9A_0</b>,-1/Alternate::<b>9A_0</b>,-1|
</pre>

### 1-2. `(キー数)_(パターン番号-1)_(グループ番号-1)`
#### 使用できるカスタム定義変数
- colorX, shuffleX, stepRtnX

#### 利用例
- **colorX, shuffleX, stepRtnX**は複数のグループを保持しているため、明示的にグループ1の設定を引用したい場合にこの指定をします。
<pre>
|stepRtn10=<b>0,-90,90,180,onigiri,0,-90,90,180</b>,onigiri|
-> |stepRtn10=<b>9A_0_0</b>,onigiri|
</pre>

### 1-3. `(部分キー名)_(接頭辞)`
#### 使用できるカスタム定義変数
- keyCtrlX, charaX, stepRtnX

#### 利用例1
- charaXに限り、接頭辞を`(部分キー名)_(接頭辞)`の形式で指定できます。
<pre>
|chara9a=<b>left,down,up,right</b>,space,<b>sleft,sdown,sup,sright</b>|
-> |chara9a=<b>4A</b>,space,<b>4A_s</b>|
</pre>

#### 利用例2
- 18keyで利用する例です。
<pre>
|keyCtrl18=<b>W,E,D3/D4,R</b>,Space,<b>Left,Down,Up,Right</b>,<b>S,D,F</b>,<b>Z,X,C</b>,<b>J,K,L</b>|
-> |keyCtrl18=<b>4W</b>,Space,<b>4A</b>,<b>3S</b>,<b>3Z</b>,<b>3J</b>|

|chara18=<b>sleft,sdown,sup,sright</b>,space,<b>aleft,adown,aup,aright</b>,<b>left,leftdia,down</b>,gor,oni,iyo,<b>up,rightdia,right</b>|
->|chara18=<b>4A_s</b>,space,<b>4A_a</b>,<b>3S</b>,gor,oni,iyo,<b>3J</b>|

|stepRtn18=<b>0,-90,90,180</b>,onigiri,<b>0,-90,90,180</b>,<b>0,-45,-90</b>,<b>giko,onigiri,iyo</b>,<b>90,135,180</b>|
-> |stepRtn18=<b>4A</b>,onigiri,<b>4A</b>,<b>3S</b>,<b>3Z</b>,<b>3J</b>|
</pre>

## 2. `-1`から`-` への省略
#### 使用できるカスタム定義変数
- scrollX

#### 利用例
<pre>
|scroll18=Flat::1,1,1,1,1,1,1,1,1,<b>-1,-1,-1,-1,-1,-1,-1,-1,-1</b>|
-> |scroll18=Flat::1,1,1,1,1,1,1,1,1,<b>-,-,-,-,-,-,-,-,-</b>|
</pre>

## 3. `(開始数字)...(終了数字)`
- 開始の数字と最後の数字を元に数字列を作成します。開始の数字には小数も使用できます。
- ほぼposX用の機能ですが、他の一部設定でも一応使うことができます。

### 3-1. `(開始数字)...(終了数字)`
#### 使用できるカスタム定義変数
- keyCtrlX, colorX, posX, shuffleX, keyGroupOrderX

#### 利用例
<pre>
|pos20=0,1,2,3,5,6,7,8,10,11,12,13,14,15,16,17,18,19,20,21|
-> |pos20=<b>0...3,5...8,10...21</b>|
</pre>

### 3-2. `(開始数字)...(+加算数)`
#### 使用できるカスタム定義変数
- keyCtrlX, colorX, posX, shuffleX, keyGroupOrderX

#### 利用例
<pre>
|pos20=0,1,2,3,5,6,7,8,10,11,12,13,14,15,16,17,18,19,20,21|
-> |pos20=0...3,5...8,10...13,14...21</b>|
-> |pos20=0...</b>+3</b>,5...<b>+3<b>,10...<b>+3</b>,b0...<b>+11</b>|
</pre>

## 4. `(対象)@:(繰り返し数)`
- カンマ区切りで同じ指定を繰り返す場合に使用できます。
キーパターンを跨いだ繰り返し($区切り)には使えません。

### 4-1. `(対象)@:(繰り返し数)`
#### 使用できるカスタム定義変数
- keyCtrlX, charaX, colorX, stepRtnX, posX, shuffleX, keyGroupX, keyGroupOrderX, scrollX, assistX

#### 利用例1
- 同じ設定を9回ずつ繰り返す例です。
<pre>
|scroll18=Flat::1,1,1,1,1,1,1,1,1,-,-,-,-,-,-,-,-,-|
-> |scroll18=Flat::1<b>@:9</b>,-<b>@:9</b>|
</pre>

#### 利用例2
- 同じ設定を6回もしくは3回繰り返す例です。keyGroupXとkeyCtrlXは設定上少し特殊で、スラッシュを含む部分が1セットとなります。
<pre>
|keyGroup25=0/1,0/1,0/1,0/1,0/1,0/1,0/2,0/2,0/2,0/2,0/2,0/2,0/3,0/3,0/3,0/1/2/3/4,0/3,0/3,0/3,0/4,0/4,0/4,0/4,0/4,0/4|
-> |keyGroup25=0/1<b>@:6</b>,0/2<b>@:6</b>,0/3<b>@:3</b>,0/1/2/3/4,0/3<b>@:3</b>,0/4<b>@:6</b>|
|
</pre>

### 4-2. `(対象1!対象2!...!対象N)@:(繰り返し数)`
#### 使用できるカスタム定義変数
- keyCtrlX, charaX, colorX, stepRtnX, posX, shuffleX, keyGroupX, keyGroupOrderX, scrollX, assistX

#### 利用例1
- "0,-90,90,180"の組を3回繰り返すような場合、下記のように書けます。
- 繰り返しパターン内ではカンマ`,`では無く`!`を使うのがポイントです。
<pre>
|stepRtnXX=0,-90,90,180,0,-90,90,180,0,-90,90,180|
-> |stepRtnXX=<b>0!-90!90!180@:3</b>|
</pre>


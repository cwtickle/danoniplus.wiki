## 補足) オブジェクト構成
Dancing☆Onigiri(CW Edition)ソースでは、  
基本的にjavascriptのDOMと呼ばれるオブジェクト構成を使っています。  
  
いくつかコアとなるオブジェクト(スプライト)があるので、  
それを押さえることでイメージがつきやすくなるかもしれません。

例えばソース内において、全てのオブジェクトは「divRoot」という  
1つのオブジェクト(スプライト)の上に乗っているので、  
「divRoot」上のオブジェクトを全て消せば、画面をクリアしたこととほぼ同じです。  
(関数で言うと、clearWindow()が同じことをやっています)  

### タイトル画面 (titleInit)
![dom1](http://cw7.sakura.ne.jp/danoni/wiki/dom1.png)

ここでは基本、「divRoot」というオブジェクトしか出てきません。  
特に記載はしていませんが、「divRoot」上にタイトル文字やボタンが乗っかってきます。  

### 設定・オプション画面 (optionInit)
![dom2](http://cw7.sakura.ne.jp/danoni/wiki/dom2.png)

「divRoot」の上の階層の「optionSprite」が出てきました。  
「optionSprite」上には、Difficultyなどの設定項目や、それに対応するボタンが乗っかります。  
オプション表示項目だけデザインを変える、といったことができるようになっています。

### 読込画面 (loadingInit)
![dom1](http://cw7.sakura.ne.jp/danoni/wiki/dom1.png)

ここもタイトルと同じです。  
ただし、ここは計算が終わるとすぐにメイン画面に飛んでしまうため、  
あまり画面としての位置づけは無いに等しいです。  

### メイン画面 (mainInit)
![dom3](http://cw7.sakura.ne.jp/danoni/wiki/dom3.png)

画面内で最もDOMを使っている箇所です。  
mainSprite/infoSprite/judgeSpriteは上下関係があり、  
mainSpriteの中で作られたオブジェクトはinfoSpriteのいずれのオブジェクトよりも  
上に来ることはありません。  
これを利用して、infoSprite上に前面に表示したいオブジェクトを置くこともできます。  

また、これらのオブジェクトは独立しているため、  
それぞれの位置・座標を変えたり、  
そのオブジェクトだけアルファを掛けるといったことができます。  

### 結果画面 (resultInit)
![dom4](http://cw7.sakura.ne.jp/danoni/wiki/dom4.png)

設定・オプション画面と構成はほぼ同じです。  


[^ Tips Indexに戻る](./tips-index)

| < [タイトルや歌詞表示に半角コンマ(,)を使う](./tips-0001-comma) | **ブックマークレット集** | [プレイ画面外のテキスト入力を有効にする](./tips-0017-external-input) > |

# ブックマークレット集

- ブックマークのアドレス欄に記載し、  
ダンおにの作品ページから起動することで使用できるブックマークレット集です。
- Discordで公開されていたものを中心にまとめています。

## 作品リプレイ (from: apoi)

### 概要

- プレイ後に表示される「DL replay data」で出力されたテキストファイルをタイトル画面の「Read replay data」から読み込むと、プレイした内容が再現されます。
- 判定タイミングを再現しているだけなので、Difficultyやオプションは適切な値に直す必要があります。

<img src="https://github.com/user-attachments/assets/5b5ba98a-7317-4126-be05-d099adb83723" width="50%"><img src="https://github.com/user-attachments/assets/3f79ae03-5834-479a-944d-87670ea9bf1c" width="50%">

### ブックマークレット

```javascript
javascript:g_customJsObj.titleEnterFrame.push(_=>{const s=()=>{return new Promise(resolve=>{const p=document.createElement('input');p.type='file';p.accept='.txt,text/plain';p.onchange=event=>{resolve(event.target.files[0]);};p.click();});};const t=f=>{return new Promise(resolve=>{const r=new FileReader();r.readAsText(f);r.onload=()=>{resolve(r.result);};});};const r=async()=>{const f=await s();const c=await t(f);try{g_rootObj.d=JSON.parse(c);alert("データを読み込みました。\nこの先の画面でPLAY!ボタンを押すとプレイデータを再生します。");}catch{alert("不正なフォーマットです。");}};const b=document.querySelector("#b");if(b===null){multiAppend(divRoot,createCss2Button(%60b%60,"Read replay data",_=>true,Object.assign({x:g_sWidth-200,y:400-40,w:200,h:40,siz:20},{resetFunc:r,}),g_cssObj.button_Default));}});g_customJsObj.main.push(()=>{g_rootObj.h=new Array(g_scoreObj.fullFrame+1);g_rootObj.h.fill({});});g_customJsObj.mainEnterFrame.push(_=>{if(!g_scoreObj.frameNum&&hasVal(g_rootObj.d)){document.onkeydown=e=>{e.preventDefault();const c=transCode(e);if(e.repeat&&!g_mainRepeatObj.key.includes(c)){return blockCode(c);}if(c===g_kCdN[g_headerObj.keyRetry]){if(g_isMac&&(keyIsDown(g_kCdNameObj.shiftLKey)||keyIsDown(g_kCdNameObj.shiftRKey))){g_audio.pause();clearTimeout(g_timeoutEvtId);titleInit();}else{g_audio.pause();clearTimeout(g_timeoutEvtId);clearWindow();musicAfterLoaded();}}else if(c===g_kCdN[g_headerObj.keyTitleBack]){g_audio.pause();clearTimeout(g_timeoutEvtId);titleInit();}else if(g_appearanceRanges.includes(g_stateObj.appearance)&&g_stateObj.filterLock===C_FLG_OFF){if(c===g_hidSudObj.pgDown[g_stateObj.appearance][g_stateObj.reverse]){changeAppearanceFilter(g_stateObj.appearance,g_hidSudObj.filterPos<100?g_hidSudObj.filterPos+1:g_hidSudObj.filterPos);}else if(c===g_hidSudObj.pgUp[g_stateObj.appearance][g_stateObj.reverse]){changeAppearanceFilter(g_stateObj.appearance,g_hidSudObj.filterPos>0?g_hidSudObj.filterPos-1:g_hidSudObj.filterPos);}}return blockCode(c);};document.onkeyup=e=>{};}if(hasVal(g_rootObj.d)){if(g_scoreObj.baseFrame>=0){g_inputKeyBuffer=g_rootObj.d[g_scoreObj.baseFrame];for(const p in g_inputKeyBuffer){if(g_inputKeyBuffer[p]){const m=g_workObj.keyCtrlN;for(let j=0;j<getKeyInfo().keyNum;j++){m[j].filter((m,k)=>p===m&&!g_workObj.keyHitFlg[j][k]&&!g_judgObj.lockFlgs[j]).forEach(()=>{g_judgObj.lockFlgs[j]=true;judgeArrow(j);g_judgObj.lockFlgs[j]=false;});}}else{for(let j=0;j<getKeyInfo().keyNum;j++){if(g_workObj.keyCtrlN[j].find(m=>keyIsDown(m))===undefined){$id(%60stepDiv${j}%60).display=C_DIS_NONE;}}}}}}else{g_rootObj.h[g_scoreObj.baseFrame]=Object.assign({},g_inputKeyBuffer);}});g_customJsObj.result.push(_=>{const r=_=>{const f=new Intl.DateTimeFormat(undefined,{year:'numeric',month:'2-digit',day:'2-digit',hour:'2-digit',minute:'2-digit',second:'2-digit',});const d=f.format(new Date()).replace(/[\/:]/g,"").replace(/\s/,"_");const i=JSON.stringify(g_rootObj.h);const b=new Blob([i],{type:"text/plain"});const u=URL.createObjectURL(b);const a=document.createElement("a");a.href=u;a.download=%60Replay_${g_headerObj.musicTitle}[${g_headerObj.difLabels[g_stateObj.scoreId]}]_${d}.txt%60;a.click();URL.revokeObjectURL(u);};if(!("d"in g_rootObj)){multiAppend(divRoot,createCss2Button(%60b%60,"DL replay data",_=>true,Object.assign({x:g_sWidth-200,y:464,w:200,h:39,siz:20},{resetFunc:r,}),g_cssObj.button_Default));}});
```

## プレイ中のリトライとタイトルバックを無効にする (from: apoi)

### 概要

- 画面下部にプレイ中のリトライとタイトルバックを無効にするチェックボックスが表示されます。
- チェックがついている間はプレイ中のショートカットが無効化されます。
- チェックを外すとリトライ⇒「Tab」キー、タイトルバック⇒「Esc」キーに割り当てられます。

<img src="https://github.com/user-attachments/assets/a9951365-60af-4834-9fc2-f041c23de80a" width="50%">

### ブックマークレット

```javascript
javascript:(function(){if(document.getElementById("preventJourney")){return;}let d=document.createElement("div");d.style.textAlign="center";d.style.marginTop="1em";let e=document.createElement("input");e.type="checkbox";e.id="preventJourney";e.style.transform="scale(1.6)";e.style.marginRight="1em";e.checked=true;g_headerObj.keyRetry=g_headerObj.keyTitleBack=0;g_headerObj.keyRetryDef=9;g_headerObj.keyTitleBackDef=27;let l=document.createElement("label");l.setAttribute("for","preventJourney");l.textContent="Disable Retry and Title back";l.style.fontSize="1.4em";d.appendChild(e);d.appendChild(l);let p=document.getElementById("canvas-frame").parentElement;p.appendChild(d);e.addEventListener("change",()=>{if(e.checked){g_headerObj.keyRetry=0;g_headerObj.keyTitleBack=0;}else{g_headerObj.keyRetry=g_headerObj.keyRetryDef;g_headerObj.keyTitleBack=g_headerObj.keyTitleBackDef;document.getElementById("lblRetrySc").innerText=g_kCd[g_headerObj.keyRetry];document.getElementById("lblTitleBackSc").innerText=g_kCd[g_headerObj.keyTitleBack];}});})()
```

## EX SCOREとMAX差分を画面上に付加 (from: すずめ)

### 概要

- EX SCOREとMAX差分をプレイ中とリザルト画面に表示します。

<img src="https://github.com/user-attachments/assets/c8c714ed-72a8-4157-8fe8-f54429953072" width="50%"><img src="https://github.com/user-attachments/assets/1749c3f8-70b2-4fbd-bb68-3f8089d7ff5b" width="50%">

### ブックマークレット

```javascript
javascript:(function(){g_customJsObj.main.push(()=>{document.getElementById("infoSprite").appendChild(makeCounterSymbol("lblExScore",g_headerObj.playingWidth-110+(g_workObj.nonDefaultSc?g_headerObj.scAreaWidth:0),"exscore",13,0)),document.getElementById("infoSprite").appendChild(makeCounterSymbol("lblMaxDiff",g_headerObj.playingWidth-110+(g_workObj.nonDefaultSc?g_headerObj.scAreaWidth:0),"maxdiff",14,0)),document.getElementById("lblMaxDiff").style.color="#ff6666",document.getElementById("lblMaxDiff").style.fontSize="12px"});const calc=()=>{let e=3*g_resultObj.ii+3*g_resultObj.kita+2*g_resultObj.shakin+g_resultObj.matari,t=(g_resultObj.ii+g_resultObj.shakin+g_resultObj.matari+g_resultObj.shobon+g_resultObj.uwan+g_resultObj.kita+g_resultObj.iknai)*3,l="MAX"+(t>e?"-":"+")+(t-e);return[e,l]};g_customJsObj.mainEnterFrame.push(()=>{let[e,t]=calc();document.getElementById("lblExScore").textContent=e,document.getElementById("lblMaxDiff").textContent=t}),g_customJsObj.result.push(()=>{let[e,t]=calc(),l=260;g_stateObj.excessive===C_FLG_ON&&(l=360),multiAppend(document.getElementById("resultWindow"),makeCssResultSymbol("lblExScore",l+90,g_cssObj.common_kita,6,"ExScore"),makeCssResultSymbol("lblExScoreS",l,g_cssObj.score,7,e,C_ALIGN_RIGHT),makeCssResultSymbol("lblMaxDiff",l,g_cssObj.score,8,t,C_ALIGN_RIGHT)),document.getElementById("lblMaxDiff").style.color="#ff6666",document.getElementById("lblMaxDiff").style.fontSize="12px"})})()
```

## カスタムJSを無効化 (from: すずめ)

### 概要

- ソースバージョンアップにより動作しなくなった作品を、カスタムJSを無効にすることで遊べるようにします。
- 作品によっては想定しない問題が発生することがあります。

### ブックマークレット
```javascript
javascript:(function(){Object.keys(g_customJsObj).forEach(k=>g_customJsObj[k]=[]);titleInit()})();
```

## スコアアタック用にベーススコアを計算 (from: すずめ)

### 概要

- 作品の結果画面を表示した状態で使うと、ベーススコアを表示します。

### ブックマークレット
```javascript
javascript:!function(){if(null==g_resultObj)alert("ダンおにページではないか、非対応作品です");else if(null==g_resultObj.fast||null==g_resultObj.slow||null==g_fullArrows)alert("非対応作品です");else{let l=g_resultObj,t=3*(l.ii+l.kita)+2*l.shakin+l.matari,e=(t/g_fullArrows/3*100).toFixed(2);alert(`ExScore:${t} (ｲｲ:${l.ii}/ｼｬｷﾝ:${l.shakin}/ﾏﾀｰﾘ:${l.matari}/ｷﾀｰ:${l.kita})\nBase:${e}pt`)}}();void(0);
```

## 辛判定換算スコア表示 (from: すずめ)

### 概要

- Fast/Slow値を使って辛判定換算のスコアを取得します。

### ブックマークレット

- [ダンおに 辛判定換算スコア計算bookmarklet](https://suzume.kirara.st/kara/)

## 作品情報を取得・Dancing☆Onigiri作品一覧へ反映 (from: goe)

### 概要

- 作品本体のページと、Dancing☆Onigiri作品一覧の登録ページにて実行すると、  
作品情報取得から作品情報登録までの作業を省略化できます。

### ブックマークレット

#### 作品取得用
```javascript
javascript:(function(){const json = {music: g_headerObj.musicTitle,url: document.location.href,artist: g_headerObj.artistName,score: [],};const endFrame = (g_headerObj.endFrame?.length > 1) ? Math.max(...g_headerObj.endFrame) : g_headerObj.endFrame;json.length = endFrame ? endFrame.isNaN ? endFrame : transFrameToTimer(endFrame) : ``;  g_detailObj.arrowCnt.forEach((arrows, id) => {const arrow = arrows.reduce((total, arrow) => total + arrow, 0);const freeze = g_detailObj.frzCnt[id].reduce((total, arrow) => total + arrow, 0);json.score[id] = {key: g_headerObj.keyLabels[id],name: g_headerObj.difLabels[id],notes: arrow + freeze,tool: g_detailObj.toolDif[id].tool.replace(`*`, ``),push3: g_detailObj.toolDif[id].push3cnt ? 1 : 0,}  });  const listener = e => {    e.clipboardData.setData(`text/plain`, JSON.stringify(json));e.preventDefault();document.removeEventListener(`copy`, listener);  };  document.addEventListener(`copy`, listener);  document.execCommand(`copy`);})()
```

#### 作品一覧の登録ページにて貼り付け
- アーティスト情報を検索後に貼り付ける必要があります。
```javascript
javascript:(function(){let json = prompt(`%E8%B2%BC%E3%82%8A%E4%BB%98%E3%81%91%E3%81%A6%E3%81%8F%E3%81%A0%E3%81%95%E3%81%84`, ``);json = JSON.parse(json);document.getElementsByName(`artistName`)[0].value = json.artist;document.getElementsByName(`musicName`)[0].value = json.music;document.getElementsByName(`times`)[0].value = json.length;document.getElementsByName(`url`)[0].value = json.url;document.getElementsByName(`password`)[0].value = `danoni`;json.score.forEach((data, id) => {document.getElementsByName(`keys${id + 1}`)[0].value = data.key;document.getElementsByName(`scoreName${id + 1}`)[0].value = data.name;document.getElementsByName(`tooldif${id + 1}`)[0].value = data.tool;document.getElementsByName(`arrowNum${id + 1}`)[0].value = data.notes;document.getElementsByName(`push3flg${id + 1}`)[1].checked = data.push3 ? true: false;  });})()
```

## イベントへの作品提出用テンプレート作成
### 概要

- 多鍵祭などのイベント提出時、ダンおにのurlを開いた状態で実行すると作品提出内容をクリップボードにコピーします。

### ブックマークレット
```javascript
javascript:(function(){copyTextToClipboard(`=== 作品提出 ===\r\n作品名 ${unEscapeHtml(g_headerObj.musicSelectUse ? g_headerObj.packageNames.join(` `):g_headerObj.musicTitle)}\r\n作曲者名 ${g_headerObj.musicSelectUse ? `多数`:unEscapeHtml(g_headerObj.artistName)}\r\n[ ${g_headerObj.musicSelectUse ? ``:g_headerObj.artistUrl||g_headerObj.artistUrls[0]} ]\r\n作品URL ${location.href}\r\n楽曲の長さ ${makeDedupliArray(g_detailObj.playingFrameWithBlank.map(a=>transFrameToTimer(a))).join(`,`)}\r\nコメント：\r\n\r\n(キー数 ${g_headerObj.keyLists})\r\n===========\r\n${g_headerObj.hashTag}\r\n`, `提出用フォーマットコピー完了`);})();
```

## ページ内のリンク先確認用
### 概要

- ページ内のリンク先を一覧化して参照できるようにします。

### ブックマークレット
```javascript
javascript:(function() {   const links = document.querySelectorAll('a');   const result = Array.from(links)     .map(link => {       const text = link.textContent.trim().replace(/\s+/g, ' ');       const href = link.href;       return `"${text}" "${href}"`;     })     .filter(item => item !== '"" ""')     .join('\n');   const newWin = window.open('', '_blank');   newWin.document.write('<pre>' + result + '</pre>'); })();
```

## 作品ページを別窓で表示
### 概要

- 作品ページを800x600のサイズで別窓で開き直します。

### ブックマークレット
```javascript
javascript:!function(){let e=(screen.width-800)/2,$=(screen.height-600)/2,t=location.href;window.open(t,"_blank",`width=800,height=600,left=${e},top=${$},resizable=yes,scrollbars=yes`),setTimeout(()=>{window.close()},1e3)}();
```

## ページ作成者
- ティックル

[^ Tips Indexに戻る](./tips-index)

| < [タイトルや歌詞表示に半角コンマ(,)を使う](./tips-0001-comma) | **ブックマークレット集** | [プレイ画面外のテキスト入力を有効にする](./tips-0017-external-input) > |

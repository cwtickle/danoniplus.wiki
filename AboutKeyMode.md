[**English**](https://github.com/cwtickle/danoniplus-docs/wiki/AboutKeyMode) | **Japanese**

| [< ゲーム内ショートカット](./Shortcut) | **多鍵の種類とキー別の機能** | [ローカルでのプレイ方法 >](./HowToLocalPlay) |

# 多鍵の種類とキー別の機能

- Dancing☆Onigiri (CW Edition)では、標準で24種類のキー（プレイスタイル）が実装されています。
- 種類によって特徴が異なるため、多種多様なプレイが楽しめます。
- カスタムキー定義により、独自のキーを作り出すこともできます。

<img src="https://raw.githubusercontent.com/wiki/cwtickle/danoniplus/wiki/keyimg/key5_02.png" width="25%">
<img src="./wiki/keyimg/key11L_01.png" width="30%">
<img src="./wiki/keyimg/key23_02.png" width="40%">

-> [従来の多鍵の説明ページはこちら](./AboutKeys-fingering)

## CW Edition標準実装キー

太字はDancing☆Onigiri 難易度表に掲載がある多鍵です。

### シングルスクロールのキー

- 下から上、上から下にだけスクロールがある標準のスタイルのキーです。

**[5key\*](./Keys-5)** | **[7key\*](./Keys-7)** | **[7ikey\*](./Keys-7i)** | [8key](./Keys-8) | **[9Akey\*](./Keys-9A)** | **[9Bkey\*](./Keys-9B)** | [9dkey](./Keys-9d) | [11ikey](./Keys-11i) | [11jkey](./Keys-11j) | [12ikey](./Keys-12i) | [17key](./Keys-17)   

### ダブルスクロールを前提とするキー

- 上下双方からノーツがスクロールされてくることが前提のキーです。
- 基本的に違う種類のレーンが複数あることが特徴で、途中で手を移動したり伸ばしたりする必要があります。

[9ikey](./Keys-9i) | [9hkey](./Keys-9h) | **[11key\*](./Keys-11)** | **[11Lkey\*](./Keys-11L)** | [11Wkey](./Keys-11W) | **[12key\*](./Keys-12)** | [13key](./Keys-13) | [14key](./Keys-14i) | [14ikey](./Keys-14i) | [15Akey](./Keys-15A) | [15Bkey](./Keys-15B) | [16ikey](./Keys-16i) | [23key](./Keys-23)  

## カスタムキー

⇒ 実例については [カスタムキーテンプレート](./tips-0004-extrakeys) をご覧ください。

## 補足: キーパターンについて

- キー定義によっては、複数のキーパターンが用意されていることがあります。
- キーパターンには割り当てされるキーが違うものや、ステップゾーンの配置が異なるものも存在します。
- キーパターンはそのキー定義を遊びやすくするために拡張されたものです。あるキーパターンでは難しくても、別のキーパターンでは遊びやすいといったこともあるので、自分の好きなキーパターンを探してみるのもいいでしょう。

<img width="40%" alt="image" src="https://github.com/user-attachments/assets/2d57536b-1138-4c06-bd95-bc59674df465" /><img width="40%" src="https://github.com/user-attachments/assets/fbe4446a-34b0-457c-b07a-1d279a26a2f0" />

- 下記のように、あるキーモードを[別のキーモード](./AnotherKeysMode)として遊ぶこともできます。
- プレイスタイルが多種存在するDancing☆Onigiri (CW Edition)ならではの特徴と言えます。

<img src="https://github.com/cwtickle/danoniplus/assets/44026291/8ee66d83-1783-4a55-972d-f1ee5b79d875" width="60%">


```mermaid
graph LR;

    subgraph 5key系
        5key
        7ikey
        9ikey
    end

    subgraph 7key系
        7key
        9Akey
        9Bkey
        11ikey
    end

    subgraph 8key系
        8key
        11jkey
    end

    subgraph 9dkey系
        9dkey
        12ikey
    end

    subgraph 11key系
        11key
        11Lkey
        13key
        14ikey
        15Akey
        15Bkey
        16ikey
    end

    subgraph 11Wkey系
        11Wkey
        9hkey
    end
    subgraph 12key系
        12key
        14key
        17key
        23key
    end

    %% 5keyからの派生
    5key --> 7key
    5key --> 7ikey
    5key ----> 11key

    %% 7key系の接続
    7key --> 7ikey
    7key --> 8key
    7key --> 9Akey
    7key --> 9Bkey
    7key ------> 9dkey
    7key ----> 11key

    7ikey --> 7key
    7ikey --> 9ikey
    7ikey --> 11key

    8key --> 9Akey
    8key ----> 11jkey
    
    9Akey --> 9Bkey
    9Akey --> 11ikey
    9Akey --> 13key
    
    9Bkey --> 9Akey
    9Bkey --> 9ikey
    
    9dkey ----> 12ikey

    %% 11key系の接続
    11key --> 11Lkey
    11key ----> 13key
    11key ----> 14ikey
    
    11Lkey --> 11Wkey
    11Lkey --> 15Akey
    11Lkey --> 15Bkey
    
    11Wkey ----> 9hkey
    11Wkey --> 15Bkey
    
    11ikey ----> 9hkey
    
    14ikey --> 15Akey
    14ikey --> 16ikey

    %% その他・多鍵盤系の接続
    12key --> 14key
    12key --> 17key
    12key --> 23key
    17key --> 23key
    15Bkey ----> 23key
```

| [< ゲーム内ショートカット](./Shortcut) | **多鍵の種類とキー別の機能** | [ローカルでのプレイ方法 >](./HowToLocalPlay) |

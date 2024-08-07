<!-- #Rainmeter -->
![Windows](https://raw.githubusercontent.com/nek7u/OhTenki-Japan/main/wiki/images/misc/badge-windows10-11.svg) [![Rainmeter](https://raw.githubusercontent.com/nek7u/OhTenki-Japan/main/wiki/images/misc/badge-rainmeter45gt.svg)](https://www.rainmeter.net/) ![](https://raw.githubusercontent.com/nek7u/OhTenki-Japan/main/wiki/images/misc/badge-scalableskin.svg)

<p><br></p>

* [Rainmeterインストールと設定](#rainmeter%E3%82%A4%E3%83%B3%E3%82%B9%E3%83%88%E3%83%BC%E3%83%AB%E3%81%A8%E8%A8%AD%E5%AE%9A)  
* [スキンのインストール](#%E3%82%B9%E3%82%AD%E3%83%B3%E3%81%AE%E3%82%A4%E3%83%B3%E3%82%B9%E3%83%88%E3%83%BC%E3%83%AB)  
* [スキンの読み込み](#%E3%82%B9%E3%82%AD%E3%83%B3%E3%81%AE%E8%AA%AD%E3%81%BF%E8%BE%BC%E3%81%BF)  
* [スキンの種類](#%E3%82%B9%E3%82%AD%E3%83%B3%E3%81%AE%E7%A8%AE%E9%A1%9E)  
* [設定](#%E8%A8%AD%E5%AE%9A)  
* [使い方](#%E4%BD%BF%E3%81%84%E6%96%B9)

<p><br></p>

## Rainmeterインストールと設定

> **Rainmeterとは**  

> **高解像度ディルプレイ向け Rainmeterの設定**

<p align="right"><a href="#"><img src="https://raw.githubusercontent.com/nek7u/OhTenki-Japan/main/wiki/images/misc/arrow_up.svg" width="48" /></a></p>



## スキンのインストール

> **スキンとは**  

スマートフォンのホーム画面に設置するウィジェットのようなもの。[Rainmeter](https://www.rainmeter.net)ではこれらをスキンと呼びます。時計、アプリケーションランチャー、システムモニターなどのスキンがあります。プログラミングの知識がなくても、テキスト エディターで手軽に製作できます。

> **スキンのインストール**  

ダウンロードした OhTenki-Japan.rmskin をダブルクリックします。スキン インストーラーの指示に従ってインストールします。  

> **スキンのアンインストール**  

スキンは通常 `C:\Users\%USERNAME%\Documents\Rainmeter\Skins\` にインストールされます。  
スキンをアンインストールするにはファイル エクスプローラーで フォルダごと削除してください。  
例: `C:\Users\%USERNAME%\Documents\Rainmeter\Skins\OhTenki Japan`  

<details><summary>more...</summary>

<br />


1. `C:\Users\%USERNAME%\Appdata\Roaming\Rainmeter\Rainmeter.ini`ファイルをテキスト エディタで開く  
2. アンインストールしたスキンの設定情報を削除する  
OhTenki Japanの場合  `[OhTenki Japan\Icon.Daily.1]`や`[OhTenki Japan\Viewer.1]`など  
```ini
[OhTenki Japan\Icon.Daily.1]
Active=0
SnapEdges=0
KeepOnScreen=0
FadeDuration=60
WindowX=0
WindowY=0
ClickThrough=0
Draggable=1
AlwaysOnTop=0
```
から  
```ini
```
3. **Rainmeter.ini**ファイルを上書き保存する  
4. スキンによってインストールされたプラグイン(**xxx.dll**)ファイルがあり、そのファイルが不要であれば（**他のスキンで使用していない場合に限る**）`C:\Users\%USERNAME%\AppData\Roaming\Rainmeter\Plugins` 内の**xxx.dll**ファイル削除が可能です  
OhTenki Japanスキンには `ConfigActive.dll`と`Mouse.dll` が付属しています


</details>

<p align="right"><a href="#"><img src="https://raw.githubusercontent.com/nek7u/OhTenki-Japan/main/wiki/images/misc/arrow_up.svg" width="48" /></a></p>

## スキンの読み込み

> **スキンの閉じ方**  

<p align="right"><a href="#"><img src="https://raw.githubusercontent.com/nek7u/OhTenki-Japan/main/wiki/images/misc/arrow_up.svg" width="48" /></a></p>

## スキンの種類

|プレビュー|名前|機能|更新|
|:-|:-|:-|:-|
|![](https://raw.githubusercontent.com/nek7u/OhTenki-Japan/main/wiki/images/howto/icon_daily.png)|お天気アイコン **Daily**<br />`Icon.Daily.1\Skin.ini`|**週間天気**<br />マウスホイールで日付切り替え<br />日付ダブルクリックで現在に戻す|20分|
|![](https://raw.githubusercontent.com/nek7u/OhTenki-Japan/main/wiki/images/howto/icon_hourly.png)|お天気アイコン **Hourly**<br />`Icon.Hourly.1\Skin.ini`|**1時間ごとの天気**<br />マウスホイールで時間切り替え<br />時間ダブルクリックで現在に戻す|15分|
|![](https://raw.githubusercontent.com/nek7u/OhTenki-Japan/main/wiki/images/howto/icon_now.png)|お天気アイコン **Now**<br />`Icon.Now.1\Skin.ini`|**現在の天気**<br />ツールチップに詳細データ|5分|
|![](https://raw.githubusercontent.com/nek7u/OhTenki-Japan/main/wiki/images/howto/viewer.png)|お天気ビューアー<br />`Viewer.1\Skin.ini`|**天気図や雨雲レーダー**など<br />スライドショー<br />マウスホイールで画像切り替え<br />ダブルクリックで拡大・縮小|15分|


<p align="right"><a href="#"><img src="https://raw.githubusercontent.com/nek7u/OhTenki-Japan/main/wiki/images/misc/arrow_up.svg" width="48" /></a></p>


## 設定

> **メニューを開く**  

1. スキンの上にマウス カーソルを合わせ、マウスで**右クリック**するとメニューが開きます  
![](https://raw.githubusercontent.com/nek7u/OhTenki-Japan/main/wiki/images/howto/skin_right-click1.png)  

2. サブメニューを開くにはマウスで**左クリック**します  
![](https://raw.githubusercontent.com/nek7u/OhTenki-Japan/main/wiki/images/howto/skin_right-click2.png)  

<p><br /></p>

> **地点の設定**  

ある場所の天気を表示するには地点（緯度・経度）の設定をしてください。

1. スキンを右クリックし、メニューから 登録地 を左クリック  
![](https://raw.githubusercontent.com/nek7u/OhTenki-Japan/main/wiki/images/howto/menu_location1.png)  

2. Google マップを開く を左クリック  
![](https://raw.githubusercontent.com/nek7u/OhTenki-Japan/main/wiki/images/howto/menu_location2.png)  

3. WebブラウザでGoogle マップが開かれるので、天気を表示したい場所に移動します。  
右クリックしメニューから緯度・経度を左クリックします。  
![](https://raw.githubusercontent.com/nek7u/OhTenki-Japan/main/wiki/images/howto/menu_location4.png)  

4. スキンを右クリックし、メニューから 登録地 を左クリック    
![](https://raw.githubusercontent.com/nek7u/OhTenki-Japan/main/wiki/images/howto/menu_location1.png)  

5. 登録地の編集 を左クリック    
![](https://raw.githubusercontent.com/nek7u/OhTenki-Japan/main/wiki/images/howto/menu_location3.png)  

6. テキスト エディタが開かれるので、場所の名前を入力します。  
緯度・経緯を貼り付け、ファイルを上書き保存します。    
![](https://raw.githubusercontent.com/nek7u/OhTenki-Japan/main/wiki/images/howto/menu_location5.png)  

7. スキンを右クリックし、メニューから 登録地 を左クリック  
![](https://raw.githubusercontent.com/nek7u/OhTenki-Japan/main/wiki/images/howto/menu_location1.png)  

8. メニューから新しく登録した場所を左クリック  
![](https://raw.githubusercontent.com/nek7u/OhTenki-Japan/main/wiki/images/howto/menu_location6.png)  

9. スキンの天気アイコンにマウス カーソルを合わせ、ツールチップを表示します。  
場所を確認します。  
![](https://raw.githubusercontent.com/nek7u/OhTenki-Japan/main/wiki/images/howto/menu_location7.png)  

💡 お天気アイコン Daily, Hourly, Now それぞれ上記 `7.`-`9.` を実行してください。  

<p align="right"><a href="#"><img src="https://raw.githubusercontent.com/nek7u/OhTenki-Japan/main/wiki/images/misc/arrow_up.svg" width="48" /></a></p>

## 使用方法

> **お天気アイコン**  

* メニュー > お天気アイコン Daily, お天気アイコン Hourly, お天気アイコン Now でスキンの読み込み・閉じる（表示・非表示）をコントロールします  
* メニュー > 登録地 で選択した場所の天気を表示します 📍 [場所を設定方法するには](https://github.com/nek7u/OhTenki-Japan/wiki/HowTo#%E8%A8%AD%E5%AE%9A)  
* 晴れや曇りアイコンにマウス カーソルを合わせるとツールチップにデータを表示します  
* スキンにマウス カーソルを合わせマウスホイールボタンを回転すると、数日・数時間先の天気を確認できます 
* スキンをマウス マウスホイールボタンでクリック（中クリック）すると、現在の日付や時刻に戻ります  
* 日付や時刻以外の部分をダブルクリックすると、WebブラウザでY!リアルタイム震度のページを表示します  


<p><br /></p>


プレビュー|設定
:-|:-
![](https://raw.githubusercontent.com/nek7u/OhTenki-Japan/main/wiki/images/howto/num_panels.png)|メニュー > 設定 > パネルの表示数 `1`
![](https://raw.githubusercontent.com/nek7u/OhTenki-Japan/main/wiki/images/howto/styles1.png)|メニュー > スタイル > テーマ > ライト テキスト
![](https://raw.githubusercontent.com/nek7u/OhTenki-Japan/main/wiki/images/howto/styles2.png)|メニュー > スタイル > テーマ > Black Perl<br />メニュー > スタイル > パネル > パネルの角丸 `32`
![](https://raw.githubusercontent.com/nek7u/OhTenki-Japan/main/wiki/images/howto/styles3.png)|メニュー > スタイル > パネル > パネルの横幅 `100`
![](https://raw.githubusercontent.com/nek7u/OhTenki-Japan/main/wiki/images/howto/label_format1.png)|メニュー > 日付や時刻 > 表示形式 > Wed



<p align="right"><a href="#"><img src="https://raw.githubusercontent.com/nek7u/OhTenki-Japan/main/wiki/images/misc/arrow_up.svg" width="48" /></a></p>

> **お天気ビューアー**  

<p><br /></p>

> **Color Tool**  

背景の色を変更するには...  
お天気アイコン > メニュー > スタイル > 背景の色 から Color Tool を起動します。  
カラー スウォッチ（色見本）から色を選ぶだけでなく、色を混ぜて好みの色を生成することもできます。  

<details><summary>参考画像</summary>

<br />

![](https://raw.githubusercontent.com/nek7u/OhTenki-Japan/main/wiki/images/howto/color_tool1.png)

</details>

<p align="right"><a href="#"><img src="https://raw.githubusercontent.com/nek7u/OhTenki-Japan/main/wiki/images/misc/arrow_up.svg" width="48" /></a></p>






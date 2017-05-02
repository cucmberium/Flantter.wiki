## 公式のAPIを使用する
公式のConsumerKeyを使用して認証している場合、会話表示と検索にて公式専用のAPIを使用するようにします。
これによって未来の会話表示が一発でできたり、検索にて1週間以上前のツイートを遡ることができるようになります。

## 会話の未来表示をする
この機能をONにすると、会話表示時に検索APIを用いて未来の会話表示を行います。
1週間以上前の会話や3人以上での会話では正常に取得できませんのでご了承ください

## リストのストリームをユーザーストリームで補完する
リストのストリームではツイッターの仕様上鍵アカウントのツイートを取得できません。
そこでユーザーストリームで受信したツイートの中から一部の鍵アカウントのツイートを用いて擬似的に表示できるようにします。

## バックグラウンド通知
この機能をONにすると通知設定でリプライ通知、DM通知のどちらか、または両方がONになっている場合に、
バックグラウンドで15分おきにツイートを確認し、リプライDMがある場合はこれを通知します。

## フォントの変更
Windowsにインストールされたフォントをツイートの表示に用いるようにします。
`Yu Gothic UI`や`Meiryo UI`などがおすすめです。

## フォントの太さの変更
フォントの太さを変えられるようになります。
`Bold`は太く、`Light`は細くなります。
フォントによっては選べる太さが少なくなります。
別のフォントをインストールして太さを合わせて変えることでタイムラインが見やすくなります。

## カスタムテーマ

Flantterでは各コントロールやカラムの背景色などを自分で変更することが可能です。
細かく設定することが可能ですが少しむずかしいため、分かる人のみ以下からテンプレートをダウンロードしてお使いください。

[https://github.com/cucmberium/Flantter.MilkyWay/tree/master/Flantter.MilkyWay/Themes/Skins](https://github.com/cucmberium/Flantter.MilkyWay/tree/master/Flantter.MilkyWay/Themes/Skins)

基本的な色を変更したい場合はDefault.xamlを変更してください。
[https://github.com/cucmberium/Flantter.MilkyWay/tree/master/Flantter.MilkyWay/Themes/Skins/Default.xaml](https://github.com/cucmberium/Flantter.MilkyWay/tree/master/Flantter.MilkyWay/Themes/Skins/Default.xaml)

色の指定は以下のように行います。

`#AARRGGBB`

* `AA` - Alpha 透明度 (0(00) - 255(FF) ,16進数表記)
* `RR` - Red 赤の濃さ (0(00) - 255(FF) ,16進数表記)
* `GG` - Green 緑の濃さ (0(00) - 255(FF) ,16進数表記)
* `BB` - Blue 青の濃さ (0(00) - 255(FF) ,16進数表記)

RGBAの順番ではないのでご注意ください。

その他不明な点がある場合はサポートアカウント([@Flantter](https://twitter.com/Flantter))に質問していただければ、
その点についてお答えします。

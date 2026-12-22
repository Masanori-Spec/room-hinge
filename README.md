# RoomHinge｜分割できる会議室の転換票

[配布ZIPをダウンロード](./RoomHinge-v1.0.zip)。GitHubの「Code → Download ZIP」ではなく、この配布ZIPを使ってください。


**東室は会議中。西室だけ先に机を並べ替えたら、全室を使うフォーラムは何時から開ける？** RoomHingeは、予約間に一律の空き時間を置く代わりに、転換前後の設営と閉鎖区画を見て当日の作業票を作ります。予約を登録・変更するサービスではありません。

English（配布ZIP内: `README.en.md`） · 比較と利用候補（配布ZIP内: `docs/comparison.md`） · 入力仕様・制約（配布ZIP内: `docs/model.md`） · 検証（配布ZIP内: `docs/verification.md`） · MIT

## まず例を見る

ZIPを展開して `examples/crew-sheet.ja.html` をブラウザで開いてください。印刷用の作業票です。閲覧だけならPythonは不要です。

架空の会場では、西室の教室型→会議型が12分、東西を開いて全室フォーラムにする作業が18分。西室は10:10まで使用中なので、10:20開始では8分足りません。東室の予約を動かさず、西室を09:33〜09:45に並べ替え、10:10〜10:28に全室を転換します。フォーラムだけ **10:28開始・11:08終了** にすると実施可。最初の作業の開始は09:30〜09:33から選べます。

## 自分の時刻表を調べる

Python 3.10以降、標準ライブラリのみ。展開フォルダーで実行（Windowsで `python` が見つからなければ `py -3`）。

```sh
python roomhinge.py examples/workshop.json --focus Forum
python roomhinge.py examples/workshop.json --focus Forum --html my-crew-sheet.html
python roomhinge.py examples/quiet-east.json --focus Forum --max-delay 30
python -m unittest discover -s tests -v
```

1. `examples/workshop.json` をコピーし、区画・設営・切り替え時間・予約を編集します。時間と名称はすべて合成例なので、実測値に置き換えてください。
2. `--focus 予約ID` は、その予約だけを後ろにずらし、長さと他の予約を固定したまま全体が成立する最小分数を調べます。上限は既定60分、最大180分、閉館まで。指定しなければ元の時刻だけを確認します。
3. 作業ごとの閉鎖区画・並行予約・開始可能時刻を確認します。東室にも音が響くなら、例 `quiet-east.json` のように `extra_block` を設定します。この場合、Forumだけを遅らせても前の西室予約は救えません。
4. `--html 新しいファイル名` は配布・印刷向けの作業票、`--json` は機械向けの結果、`--lang en` は英語表示です。既存ファイルは上書きしません。

退出コード：0＝元の時刻で実施可、1＝元の時刻で不可（修正案がある場合も1）、2＝入力・出力エラー。登録・通信・アカウント・実行料金なし。同時に動ける作業班は1組。騒音、什器の数量、移動の安全性などは自動判定しません。

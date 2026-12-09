# Change Log

## v2.23.5
- upd: ライブラリ更新 (@famibee/bluesnovel@0.20.1)
- upd: electron 45.6.2、vite 8.4.2
- feat(frames): Sキーでクイックセーブ、Lキーでクイックロードできるようにした

右クリックメニューの説明にあるSキー・Lキーが、割り当てが無く効いていなかった。
frames/_archive.sn に [event key=s] と [event key=l] の2行を足した（システムメニューのボタンと同じ処理）。
既存の作品に入れる場合は、同じ2行を足す。

bluesnovel 0.20.1 で、アプリ版の不具合が直っている。
- しおりのサムネイルに、HTMLフレームで作ったセーブ画面が写り込む
- [snapshot] のダウンロード保存で、保存先ダイアログが出て完成しないことがある（ダウンロードフォルダへ直接保存）

## v2.23.4
- upd: ライブラリ更新 (@famibee/bluesnovel@0.20.0)

bluesnovel 0.20.0 で、動きが変わる点。
- ホイールに割り当てた動作（履歴表示の上回転など）が効くようになった
- 割り当ての無いホイールは、下回転で読み進め、上回転で読み戻り（これまでと逆）
- アプリ版のプレイデータの書き出しは .swpd から .spd に変わる（以前の .swpd も読み込める）
- アプリ版で開けるURLは、http・https・mailto と相対指定に限る
- HTMLの画面内のクリックで、[event key=click] の動作を実行する

読み込み中の操作、タッチやマウスの操作、しおりの保存の不具合も直っている。

- docs(frames): 操作説明の履歴表示のホイール方向を上回転に修正

履歴表示は [event key=upwheel] で予約しているが、
操作説明では下回転になっていた。

## v2.23.3
- upd: ライブラリ更新 (@famibee/bluesnovel@0.19.1)
- fix(package): パッケージ版の「このアプリについて」でアイコンが出ない件を修正

build.files に doc/icon.png と src/main/about-window.css が無く、
パッケージに含まれていなかった。

## v2.23.2
- upd: ライブラリ更新 (@famibee/bluesnovel@0.19.0)

## v2.23.1
- fix: 暗号化した動画が再生できるよう、CSPにmedia-src 'self' blob:を追加

## v2.23.0
- refactor: electron-vite を廃止し Vite + vite-plugin-electron 構成に移行

tmp_esm_uc と同じ構成に揃える。electron.vite.config.ts を削除し、
main/preload/renderer を vite.electron.config.ts の1ファイルに統合。
main.ts は vite-plugin-electron が ESM(.js) で出力するため、
electron-vite が自動注入していた __dirname / require を自前で用意し、
electron-vite固有の `?url&asset` クエリimportを廃止して実パス解決に変更。
tsconfig の include パスも新構成に合わせて調整した。

あわせて、ソースで未使用だった js-yaml・node-abi 依存を削除し、
@famibee/bluesnovel の file: 参照を通常バージョンへ復帰、
rimraf 依存とそれに伴うスクリプトを整理した。
## v2.22.1
- fix(sysmenu_draw_h): システムメニューのボタン位置ズレ・ちらつきを修正
	sysmenu_top計算がconst.sn.lay.mes.back.y（文字レイヤの内部状態）を参照していたが、
	[trans]反映前はまだ古い値のことがあった。症状：
	(a) システムメニューのボタン位置が文字レイヤ上端とズレる
	(b) タイトル→本文の遷移で一瞬ボタンが古い位置に見える（ちらつき）

	呼び出し元txt_lay_fullscreenのローカル確定値t（文字レイヤ上端）を
	[sysmenu_draw_h * h=&h t=&t]で直接渡すようにし、sysmenu_top計算をt基準に変更。
	const.sn.lay.mes.back.y参照はやめた（省略時のデフォルトとしては残す）。
- fix(frames): ask_ync の remember_key 省略時にロード確認ダイアログが出ない不具合を修正
	[set_frame] は空文字テキストを「属性なし」とみなして弾くため、remember_key を
	渡さない ask_ync 呼び出し（クイックロード確認など）で _ry_rk が空文字になると
	val_rk の set_frame が textは必須ですエラーで落ちていた。val_rk を単独送信せず
	val_dic の JSON に rk として同梱し、空文字でも全体は非空文字列になるよう変更。
## v2.22.0
- upd: ライブラリ更新
	- @famibee/bluesnovel@0.14.0
	- vite@8.3.0
## v2.21.1
- upd: ライブラリ更新
	- @famibee/skynovel_esm@2.0.1
	- vite@8.0.0-beta.3
- build(vite.config.ts): vite v8 対応に
- fix: その他ビルド設定手直し
- remove(doc/prj/frames/_album.sn): [stopfadese] 使用箇所削除
## v2.21.0
- fix: フレーム画面でメモリリーク修正
	- doc/prj/frames/_album.htm
	- doc/prj/frames/_archive.htm
	- doc/prj/frames/_config.htm
	- doc/prj/frames/_log.htm
	- doc/prj/frames/_submenu.htm
	- doc/prj/frames/_yesno.htm
- fix: ライブラリ更新
## v2.20.0
- feat(doc/prj/theme/trial.sn): 「体験版はここまで」スクリプト追加
- feat(doc/prj/script/ss_000.sn): 【設定画面】-【テンプレ】で「体験版か」チェックを入れた場合、trial.sn に飛ぶ処理追加
- fix(setting.sn): 場所移動 doc/prj/script/ -> doc/prj/theme/
- fix: cjs テンプレ v2.20.0 相当
## v2.19.2
-fix(doc/prj/script/setting.sn): 体験版では初期タイトルを【タイトル + ' 体験版'】にするように
## v2.19.1
- fix: ESM化における修正
- fix: cjs テンプレ v2.19.0 相当
## v2.19.0
- feat(electron.vite.config.ts): アプリも自動リロード対応
- feat(src/CustomHmr.ts): json もファイル変更監視対象に
- fix(src/renderer/renderer.ts): 型名変更対応

- cjs テンプレ v2.19.0 相当
- feat(src/main/about-window.css): 「このアプリは……」ウインドウのデザインを調整できる css 追加
	- 「このアプリは……」でアイコンが出るか
		- アプリ起動
		- パッケージ版
	- 「このアプリは……」で css が使えるか
		- アプリ起動
		- パッケージ版
- fix(src/main/main.ts): 「このアプリは……」ウインドウを出し->閉じ->出しで内部エラーになる件
- fix(package.json): homepage 削除
	- 「このアプリは……」ウインドウに表示されるので
- fix(src/renderer/index.html): Content-Security-Policy に「data: blob:」追記
- fix(src/tsconfig.node.json): "types": ["electron-vite/node"] 追加
- fix(src/tsconfig.web.json): "types": ["electron-vite/node"] 追加
- fix: ライブラリ更新
	- doc/prj/frames/lib/bootstrap.min.css
	- doc/prj/frames/lib/bootstrap.min.js
## v2.18.8
- cjs テンプレ v2.18.8 相当
- fix(src/main/main.ts): 「このアプリは……」でアイコンが出ない件
- fix(src/main/main.ts): package.json から publisher を読み込むように
- fix(package.json): publisher 項目追加
## v2.18.3
- feat: .sn ファイル保存で自動リロードするように
## v2.18.2
- cjs テンプレ v2.18.6 相当
- fix(src/main/main.ts): システムメニュー名をアプリ名になど修正
- fix(doc/prj/script/sub.sn)
	- [grp se=] がファイル存在エラーにならない件修正
		- テンプレ修正（新旧）効果音ファイル名→音声ファイル名
	- [page key]指定を追加
- fix(doc/prj/frames/_submenu.sn): 不要な[page key]指定を削除
- fix(doc/prj/theme/ext_lang.sn): 多言語対応データ、ボタンの「強制スキップ」「自動読み進み」について追記
- fix: ライブラリ更新
	- Bootstrap v5.3.3 -> v5.3.8 に更新
	- fix(package.json): electron-builder を <26.0.15 指定し固定
		- 最新 electron-builder@26.0.20(beta) だとエラーになるため
		- ✅ v26.0.15 ok
		- ❌ v26.0.16 GH_TOKEN err
		- ❌ v26.0.17 nor using env "GH_TOKEN"
		- ❌ v26.0.18 Command failed: which python
		- ❌ v26.0.19 Command failed: which python
		- ❌ v26.0.20 Command failed: which python
-fix: 【 chk_exist_tw=true】削除
## v2.18.1 相当に更新（2025-05-11）
- fix: humane でエラーが出ていたのを修正
## v2.18.0
### 2025-01-10
- vite 6 系だと electron-vite によりバッチファイル系でエラーがわかりにくいのでしばし 5.4.11 で
### 2024-12-25
- electron-vite がサポートするまで、vite は 5 で
	- Vite 6 support · Issue #673 · alex8088/electron-vite https://github.com/alex8088/electron-vite/issues/673
### 2024-12-24
- vite の public フォルダではなく、既存の doc フォルダ名に合わせる
	- （既知の問題）ロード画面で画像ロード失敗する
### 2024-11-25
- web版でタイトル画面表示まで
### 2024-11-23
- Initial commit (ESM版として)

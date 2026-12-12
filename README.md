# jQuery 1.12.4-SecPatched20261212

IE8 互換を維持しつつ、jQuery 1.12.4 の既知の脆弱性をバックポート修正したセキュリティパッチ版です。

## ファイル構成

| ファイル | サイズ | 用途 |
|---|---|---|
| `jquery-1.12.4-SecPatched20261212.min.js` | 約 97 KB (97,039 bytes) | 本番用（パッチ適用・IE8 互換ミニファイ・純 ASCII） |
| `jquery-1.12.4-SecPatched20261212.js` | 約 294 KB (294,140 bytes) | 監査・差分確認用（パッチ適用・非圧縮ソース） |
| `jquery-1.12.4.js` | 約 293 KB (293,430 bytes) | オリジナル版（未パッチ・比較用ベース） |

## 修正済み脆弱性（CVE）

| CVE | 種別 | 修正内容 |
|---|---|---|
| **CVE-2015-9251** | XSS（Ajax） | クロスドメイン通信かつ `dataType` 未指定時のスクリプト自動実行を無効化（`ajaxPrefilter`） |
| **CVE-2019-11358** | Prototype Pollution | `jQuery.extend` で `__proto__` キーを無視（deep / shallow 両対応） |
| **CVE-2020-11022**<br>(CVE-2020-23064) | XSS（DOM 操作） | `jQuery.htmlPrefilter` を恒等関数に変更し、自己終了タグの正規表現展開を廃止 |
| **CVE-2020-11023** | XSS（DOM 操作） | `support.option` 判定を追加し、`<option>` の `<select>` ラップを IE9 以下のみに限定・`rtagName` を厳格化 |

※ **CVE-2020-7656** は jQuery 1.9.0 未満のみが対象のため、1.12.4 ベースでは元から影響を受けません。

## 互換性・注意点

- **IE8 動作保証**
  - ES3 厳格構文準拠・予約語プロパティ回避・IE8 スコープバグ回避・純 ASCII 出力（Shift_JIS / EUC-JP 環境対応）でミニファイ済み
  - IE8〜IE9 では `support.option === false` となり、`<option>` の自動ラップが維持されるため既存動作を損ないません
- **仕様変更（セキュリティ修正に伴う影響）**
  - `htmlPrefilter` の変更により、`<div><span/></div>` のような複合 HTML 内の不正な自己終了タグは自動展開されません（単体タグ `$("<div/>")` は従来通り動作します）
  - クロスドメイン Ajax でスクリプトを実行する場合は、明示的に `dataType: "script"` の指定が必要です

## 使い方・確認方法

```html
<script src="jquery-1.12.4-SecPatched20261212.min.js"></script>
```

ブラウザコンソールで適用バージョンを確認できます：

```js
$.fn.jquery
// => "1.12.4-SecPatched20261212"
```

## ライセンス

元の jQuery 1.12.4 と同じく **MIT License** に準拠します（Copyright jQuery Foundation and other contributors）。

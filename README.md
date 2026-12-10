# Liminalia 公式プラグイン

[Liminalia Studio](https://liminalia.skyta.dev/) の「プラグイン」画面（または `lim plugin search`、`lim plugin install`）から、外部ランタイムや外部接続が必要な機能をプロジェクトに追加できます。インストールしたプラグインはプロジェクトの `plugins/<id>` に保存され、開き直すと有効になります。

探索パート、高度な演出、多言語翻訳、PSD 立ち絵のインポート、TyranoScript への書き戻し、自動テスト、ストア配信などの機能は Liminalia 本体に標準搭載されているため、プラグインの追加は不要です。

## 公式プラグイン一覧

| プラグイン | 分類 | 主な用途 |
| --- | --- | --- |
| [Live2D](plugins/live2d) | 立ち絵の動き | Live2D Cubism モデルを立ち絵に表示（Cubism Core は別途配置） |
| [Spine](plugins/spine) | 立ち絵の動き | Spine 骨格アニメーションを立ち絵に表示（ランタイムは別途配置） |
| [外出先から接続](plugins/remote-connect) | 制作画面 | Cloudflare Access 経由で Studio に接続（Cloudflare Tunnel と `cloudflared` が必要） |

Live2D と Spine の使い方およびランタイムの入手先は [立ち絵の動き](https://liminalia.skyta.dev/docs/live2d-spine/) を参照してください。

## 開発と配布

Node.js 22 を使います。

```sh
npm ci
npm run typecheck
npm test
npm run build -- v0.3.0
```

各プラグインのバージョンは `plugins/<id>/package.json` で管理します。生成した `dist/catalog.json` とすべての `dist/*.limplugin.json`、`dist/*.guide.json` を同じ GitHub Release に添付してください。

利用条件は [LICENSE](LICENSE) を参照してください。

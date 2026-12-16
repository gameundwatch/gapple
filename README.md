# gapple

プロジェクトの機能・不具合・技術的負債を、1つの YAML で管理するスキル。反映済みの項目も未反映の項目も
`docs/gapple/features.yaml` に置く。

```
発言 ─▶ SKILL.md ─(手で編集)─▶ <repo>/docs/gapple/features.yaml
                                       │
                                       ▼
                    scripts/gapple.py(一覧・検索・検査。書き込まない)
```

| 扱う内容 | 頼み方の例 |
| --- | --- |
| 機能・不具合・技術的負債を足す | 「このバグを記録して」 |
| 後回しにして、理由を残す | 「これは後回しにする」 |
| 残りの項目と優先度を見る | 「未実装は何?」 |
| 反映した版を記録する、調べる | 「この機能はどの版で入った?」 |
| 旧い課題番号から項目を引く | 「ISSUE-009 は何だった?」 |

リリースの実行と、項目に属さない決定の記録は扱わない。

| ファイル | 役割 |
| --- | --- |
| [skills/gapple/SKILL.md](skills/gapple/SKILL.md) | 欄の定義、書き方、追加と反映の手順、`/gapple` |
| [skills/gapple/scripts/gapple.py](skills/gapple/scripts/gapple.py) | `list` / `find` / `check` |

YAML はスキルの外に置く。スキルを差し替えてもデータは残る。

| プロジェクト側のファイル | 役割 |
| --- | --- |
| `docs/gapple/features.yaml` | データの正本。手で編集する |
| `docs/gapple/index.html` | YAML から生成する表示用の HTML の置き場。生成機能は未実装 |

## 必要なもの

Python 3 と PyYAML(`python3 -m pip install pyyaml`)。

## 導入

プロジェクトごとに置く。

```
git clone https://github.com/gameundwatch/gapple.git
mkdir -p <repo>/.claude/skills
cp -R gapple/skills/gapple <repo>/.claude/skills/
```

コピーの代わりにシンボリックリンクでもよい。YAML は最初の項目を書くときにスキルが作る。

## 確認

`docs/gapple/features.yaml` があるリポジトリの中で実行する。

```
python3 .claude/skills/gapple/scripts/gapple.py check
```

規則どおりなら `ok: N items`、誤りがあれば項目ごとの理由を出して終了コード 1 を返す。

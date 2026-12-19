# ai-work-skills

Codex向けの日本語スキル集です。依頼の目的に合わせて、次のスキルを選べます。各リンク先に適用条件と手順があります。

| スキル | 使う場面 |
| --- | --- |
| [business-reading-deck](skills/business-reading-deck/SKILL.md) | 口頭説明なしで判断できる配布資料の全体構成、制作、レビュー |
| [humanize-ja-presentation](skills/humanize-ja-presentation/SKILL.md) | 日本語の発表原稿、投影文、読み上げ台本の改稿 |
| [brainstorming](skills/brainstorming/SKILL.md) | 仕組みの異なる複数の案を考え、違いを比較 |
| [unslop-anything](skills/unslop-anything/SKILL.md) | 指定した画面の操作性や読みやすさを確認し、ソースを自動検査 |
| [create-prd](skills/create-prd/SKILL.md) | 製品や機能の初版を判断するPRD（製品要求仕様書）の作成・レビュー |
| [identify-assumptions-existing](skills/identify-assumptions-existing/SKILL.md) | 既存製品の特定の変更案で、崩れると影響が大きい前提と検証順を整理 |
| [opportunity-solution-tree](skills/opportunity-solution-tree/SKILL.md) | 一つの成果から、利用者の課題、複数の解決案、検証方法を対応づける |

## 導入と確認

1. 利用が認められたスキルを選び、既存の一覧で同名の登録と保存先を確認します。同名の旧版があれば、そのまま追加せず、旧版をスキルの検索対象外に退避できるか確認してください。共有設定は管理者に確認します。
2. プロジェクト内だけで使う場合は、そのルートの `.agents/skills/` に、選んだスキルのフォルダを丸ごとコピーします。例は `.agents/skills/create-prd/SKILL.md` です。全案件に適用する場合はユーザーのホームの `.agents/skills/` を使い、同じものを両方に置かないでください。
3. 新しいチャットでスキル一覧を開き、導入した名前が各1件で、参照先が今回の版であることを確認します。表示が更新されない場合は作業を保存してCodexを再起動します。
4. 下の例のように名前を指定し、架空の題材で試します。実行記録で対象のスキルが読み込まれたことと、回答にその手順が反映されたことを別々に確認します。戻す場合は今回追加した版だけを検索対象外へ移し、退避した旧版を元に戻します。

## 使い方

スキルを認識済みのCodexで、依頼にスキル名を添えます。たとえば、架空の予約機能について「`$create-prd` で初版の要求仕様書をまとめて」のように指定します。`unslop-anything` は明示指定で使います。複数の目的がある場合は、まず成果物の中心に当たるスキルを使います。たとえば、発表用の投影文や台本を整える場合は `humanize-ja-presentation`、配布版をページ単位で設計する場合は `business-reading-deck` が該当します。

## 画面の自動検査

[unslop-anything](skills/unslop-anything/SKILL.md) にはJavaScriptの検査プログラムが含まれます。利用が許可された環境で、Node.jsを使ってローカルで実行します。ほかの6件には実行プログラムは含まれません。

依頼例は「`$unslop-anything scan` で、Web用の架空の予約フォーム `demo/form.html` だけを自動検査してください。ソースは変更せず、優先度の高い指摘と実画面で確認が必要な点を分けてください」です。検査結果には対象のファイル名や行番号が含まれるため、扱いは元の資料と同じにしてください。検査を実行できない場合は、そのことを明記し、読める範囲で確認します。

## 出所と許諾表示

`business-reading-deck`、`humanize-ja-presentation`、`brainstorming` の3件には、独自に書き起こした手順と架空の例を掲載しています。以下の4件のMITライセンスはこの3件には適用されません。

次の4件は各フォルダのMITライセンスと出所・変更説明を参照してください。

- [unslop-anything](skills/unslop-anything/NOTICE.md)
- [create-prd](skills/create-prd/NOTICE.md)
- [identify-assumptions-existing](skills/identify-assumptions-existing/NOTICE.md)
- [opportunity-solution-tree](skills/opportunity-solution-tree/NOTICE.md)

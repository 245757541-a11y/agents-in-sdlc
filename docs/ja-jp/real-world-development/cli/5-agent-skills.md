---
title: "レッスン 5 - quality-checks skill をカスタマイズして使う"
description: "既存の quality-checks skill を確認し、レポート形式をカスタマイズして、フィルタリング機能を検証します。"
authors:
  - geektrainer
lastUpdated: 2026-09-29
---

コードを書くこと以外にも、テスト、lint、継続的インテグレーション（CI）のさまざまな作業があります。

このようなタスクには、**agent skills** が適しています。skill を使うと、これらの操作を正しく実行する方法を Copilot に伝えられます。

このレッスンでは、次のことを行います。

- 既存の `quality-checks` skill を確認します。
- 結果の報告形式をカスタマイズします。
- skill を再読み込みして実行します。

## シナリオ

Tailspin Toys は、ユニット テスト、lint、型チェックに `quality-checks` skill を使っています。チームは結果を読みやすくするため、報告形式を改善したいと考えています。

## Instructions、スクリプト、リソース

Agent skill は、再利用可能なタスクの instructions、実行可能なスクリプト、補助リソースをまとめ、必要なときにエージェントが読み込めるようにします。基本的には、skill と同じ名前のフォルダーと、その中の Markdown ファイル `SKILL.md` で構成されます。Markdown には、skill の名前と説明を定義する frontmatter、その機能の概要、呼び出すタイミングのガイダンスが含まれます。skill のフォルダーには、呼び出されたときに使うスクリプトやその他のリソースを含むサブフォルダーを追加できます。

> [!NOTE]
> skill に追加のフォルダーやファイルは必須ではありません。Tailspin Toys の `quality-checks` skill は、プロジェクト既存のコマンドを使うため、`SKILL.md` のみで構成されています。

skill は、チームで共有して再利用できるリポジトリ資産としてプロジェクトの `.github/skills` に配置できます。また、ユーザーの skill フォルダー `~/.copilot/skills` に配置することもできます。

## Skill を確認する

Tailspin Toys チームがユニット テスト、lint、型チェックの実行に使う `quality-checks` skill を確認しましょう。

1. Codespace に戻ります。Codespaces エディターで `.github/skills/quality-checks/SKILL.md` を開きます。
2. 冒頭の `name` と `description` を読みます。説明は Copilot が skill を呼び出すタイミングを判断するのに役立ちます。
3. instructions を読み、テストと lint の手順を Copilot に伝える方法を確認します。
4. skill に **Results output formatting** セクションがまだないことを確認します。

## 変更前に skill を実行する

Copilot CLI から直接 skill を呼び出すことも、自然言語で依頼することもできます。3 つのチェックを実行するよう Copilot に依頼しましょう。

1. Interactive モードでフィルタリングの会話に戻ります。
2. 次のプロンプトを使います。

   ```plaintext
   Run the quality-checks skill for unit tests, lint, and type checks.
   ```

3. 最後に表示されるレポートを確認します。

## レポートをカスタマイズする

実行したチェック、成功したかどうか、ツールが報告した内容を明確に示すレポートに改善しましょう。

1. `.github/skills/quality-checks/SKILL.md` に戻ります。
2. ファイルの最後に次のセクションを追加します。

   ```markdown
   ## Results output formatting

   Upon completion, report each command that ran and whether it passed, failed, or was blocked. Include test counts, durations, errors, warnings, and other metrics only when the tool reports them. Identify the next action for any failure or blocker, and never describe a skipped or incomplete check as passed.
   ```

3. ファイルは自動的に保存されます。

## 更新した skill を実行する

変更を加えたので、動作を確認しましょう。Copilot CLI は会話を再起動しなくても編集済みの skill を再読み込みできます。

1. 次を入力します。

   ```plaintext
   /skills reload
   ```

2. 先ほどと完全に同じプロンプトを使います。

   ```plaintext
   Run the quality-checks skill for unit tests, lint, and type checks.
   ```

3. 最後に表示されるレポートを確認し、最初のレポートと比較します。

## まとめと次のステップ

既存の agent skill をカスタマイズして使いました。このレッスンでは、次のことを行いました。

- ユニット テスト、lint、型チェックを実行する `quality-checks` skill を確認しました。
- 結果の報告形式をカスタマイズしました。
- skill を再読み込みして実行しました。

この変更はフィーチャー PR に含めます。次は [Playwright MCP サーバー][next-lesson]を使い、Copilot がサイトを直接操作できるようにします。

## Skill の例

以下のコミュニティの例は参考資料であり、追加のタスクではありません。

- [Agent Skills 仕様][skill-spec]
- [コントリビューションのワークフロー：`make-repo-contribution`][contribution-example]
- [要件ドキュメント：`prd`][prd-example]
- [図とエクスポート用スクリプト：`drawio`][drawio-example]
- [ブラウザー テスト：`webapp-testing`][browser-example]

[previous-lesson]: ../4-custom-instructions/
[next-lesson]: ../6-mcp-playwright/
[skill-spec]: https://agentskills.io/specification
[contribution-example]: https://github.com/github/awesome-copilot/tree/main/skills/make-repo-contribution
[prd-example]: https://github.com/github/awesome-copilot/tree/main/skills/prd
[drawio-example]: https://github.com/github/awesome-copilot/tree/main/skills/drawio
[browser-example]: https://github.com/github/awesome-copilot/tree/main/skills/webapp-testing

---
title: "レッスン 4 - カスタム instructions で Copilot を導く"
description: "リポジトリの instructions を確認し、ドキュメント作成の規則を追加して、フィルタリングのコードに適用します。"
authors:
  - geektrainer
lastUpdated: 2026-09-18
---

生成 AI を使うときは、コンテキストが重要です。タスクを特定の方法で進める必要があるなら、その指針を Copilot が参照できるようにします。[Instruction ファイル][instruction-files]では、作成するコードの内容だけでなく、その構成方法も示せます。フィルタリング機能を実装したので、Copilot が使った instructions を確認し、ドキュメント作成の規則を追加して、コードに適用します。

このレッスンでは、次のことを行います。

- リポジトリ instructions とパスを対象にした instruction ファイルが、エージェントにどのように適用されるかを確認します。
- コーディング規約が守られるように instruction ファイルを更新します。
- instruction ファイルがコードに与える影響を確認します。

## シナリオ

Tailspin Toys には、開発手法に関するガイドラインと要件があります。たとえば、次のようなものです。

- コメントでは、コードを言い換えるのではなく、意図や自明でない判断を説明します。
- `db/` と `src/lib/` のエクスポートされた関数には、目的、パラメーター、戻り値を説明する TSDoc/JSDoc を記述します。該当する場合は、注入可能な `db` 引数も含めます。
- 再利用可能な Astro コンポーネントには `Props` の契約を記述し、関連コードが変更されたときにコメントも最新の状態にします。
- 既存のフォーマットと lint のガイダンスを維持します。

Instruction ファイルを使い、Copilot がこれらのプラクティスに沿って作業できるようにします。

## Instruction ファイル

カスタム instructions を使うと、コーディング スタイルや要件に関するコンテキストと希望を Copilot に伝えられます。コーディング規約、ライブラリ、コードに含めたいコメントの種類などを指定でき、関連性の高い提案やコード スニペットを得るのに役立ちます。リポジトリ全体、または特定の種類のファイルに対して instructions を作成できます。

Instruction ファイルには、次の 2 種類があります。

- `.github/copilot-instructions.md` は、リポジトリへのすべてのリクエストで Copilot に送信される単一の instruction ファイルです。ほとんどのチャットや CLI リクエストに関係する、プロジェクト全体の情報を記載します。
- `.github/instructions/*.instructions.md` は、特定の言語、ファイルの種類、タスクのためのガイドラインを記載します。

> [!NOTE]
> 他の instruction 形式やそのサポート状況は、環境によって異なります。特定の形式に依存する前に、[カスタム instructions のサポートに関するリファレンス][custom-instructions-support]を確認してください。

## このプロジェクトのカスタム instruction ファイルを確認する

プロジェクトに含まれる instruction ファイルを確認して、変更前の状態を見ておきましょう。

1. Codespace に戻ります。
2. Codespaces エディターで（ターミナルではなく）`.github/copilot-instructions.md` を開きます。
3. プロジェクトの概要とコーディング ガイダンスを確認します。これらの instructions は、このリポジトリでの Copilot とのすべてのやりとりに適用されます。
4. `.github/instructions` フォルダーを開きます。Astro ファイル、Drizzle データ レイヤー、テストなどの instructions を確認します。
5. `.github/instructions/unit-tests.instructions.md` を開き、先頭の `applyTo` フィールドを確認します。この glob に一致したファイルに instructions が適用されます。
6. `.github/instructions/drizzle.instructions.md` を開き、他の instruction ファイルや既存のプロジェクト ファイルへのリンクを確認します。これにより、大きな instruction セットを再利用可能な小さなファイルに分け、Copilot が参考にできる例を示せます。

## チームのガイダンスに合わせて instruction ファイルを更新する

既存のファイルは有用ですが、まだ不足があります。コアの `copilot-instructions.md` を変更して、新しく生成される TypeScript に TSDoc コメントを追加するよう指示します。

1. `.github/copilot-instructions.md` で **Code formatting guidance** という見出しを探します。およそ 35 行目にあります。
2. 最後の箇条書きとして、次を追加します。

   ```markdown
   - All new TypeScript should contain TSDocs comments for documentation purposes.
   ```

ファイルは自動的に保存されます。

## 更新したガイダンスを使う

Copilot CLI は会話の開始時にリポジトリの instructions を読み込みます。更新した instructions を保存したら、フィルタリングのコンテキストを保ったまま会話を終了して再開し、Copilot に新しいガイダンスを適用させます。

1. フィルタリングの会話がまだ開いている場合は、`/exit` を入力して終了します。Copilot CLI は会話を自動的に保存します。
2. リポジトリのルートで `game-filters-cli` ブランチにいることを確認し、保存済みの会話を再開します。

   ```bash
   copilot --resume
   ```

   プロンプトが表示された場合は、フィルタリングの会話を選択し、`game-filters-cli` ブランチがチェックアウトされていることを確認します。
3. 次のプロンプトを使い、更新したガイダンスを適用するよう Copilot に依頼します。

   ```plaintext
   We just updated our instructions and code guidance. Can you please update the code you generated to match that guidance?
   ```

4. `/diff` を入力し、変更された TypeScript ファイルを確認します。新しい TSDoc コメントが追加され、コードを正確に説明していることを確認します。

## まとめと次のステップ

Copilot CLI が instruction ファイルを参照する方法を確認し、新しい規則を機能に適用しました。具体的には、次のことを行いました。

- リポジトリ instructions とパスを対象にした instruction ファイルが、エージェントにどのように適用されるかを確認しました。
- コーディング規約が守られるように instruction ファイルを更新しました。
- instruction ファイルがコードに与える影響を確認しました。

次は、[再利用可能な quality-checks skill をカスタマイズして実行][next-lesson]し、lint とテストが一貫して実行されるようにします。

## リソース

- [Copilot CLI にカスタム instructions を追加する][instruction-files]
- [カスタム instructions のサポート][custom-instructions-support]
- [カスタム instructions の作成に関するベスト プラクティス][instructions-best-practices]
- [Awesome Copilot — instruction ファイルなどのリソース集][awesome-copilot]

[instruction-files]: https://docs.github.com/copilot/how-tos/copilot-cli/customize-copilot/add-custom-instructions
[instructions-best-practices]: https://docs.github.com/copilot/concepts/prompting/response-customization#writing-effective-custom-instructions
[awesome-copilot]: https://awesome-copilot.github.com/
[custom-instructions-support]: https://docs.github.com/copilot/reference/custom-instructions-support
[previous-lesson]: ../3-agent-modes/
[next-lesson]: ../5-agent-skills/

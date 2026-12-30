---
title: "演習 1 - カスタム instructions（VS Code）"
authors:
  - geektrainer
lastUpdated: 2026-06-30
---

[← 前のレッスン：前提条件][previous-lesson] · [次のレッスン：Agent mode →][next-lesson]

生成 AI を使うときは、コンテキストが重要です。タスクを特定の方法で進める必要がある場合や、Copilot に知っておいてほしい背景情報がある場合は、そのコンテキストを参照できるようにします。Copilot と特定のコンテキストを共有する方法はいくつかあります。特に重要なのが[instruction ファイル][instruction-files]です。コード生成の指針を伝えるために使います。

この演習では、次のことを行います。

- リポジトリのカスタム instructions とパスを対象にした instruction ファイルを通じて、プロジェクト固有のコンテキスト、コーディング ガイドライン、ドキュメント標準が Copilot にどのように伝わるかを確認します。
- *現在の* instructions を使い、フィルタリング用の最初のデータ部分（publishers helper）を生成します。
- `.github/copilot-instructions.md` にリポジトリ全体に適用する規則を追加します。
- 同じプロンプトをもう一度実行し、生成コードに新しい規則が適用される様子を確認します。
- instructions の更新とフィルタリングの一部を `main` にコミットし、次の演習で Copilot が更新済みのガイダンスを使えるようにします。

> [!CAUTION]
> 生成されたコードが、指定した規則の一部に従わない場合があります。Copilot は確率的に動作します。この演習では、指示の更新後に出力が一字一句一致することではなく、動作がどのように変化するかを確認します。

## Instruction ファイル

### シナリオ

Tailspin Toys には、開発手法に関するガイドラインと要件があります。たとえば、次のようなものです。

- データ レイヤーには、必ずユニット テストを用意します。
- UI はダーク モードで、現代的な見た目にします。
- コードに TSDoc doc comment を使ってドキュメントを追加します。
- 各ファイルの先頭に、ファイルの役割を説明するコメント ブロックを追加します。

Instruction ファイルを使い、Copilot がこれらのプラクティスに沿って作業できるようにします。

### カスタム instructions

カスタム instructions を使うと、コーディング スタイルや要件に関するコンテキストと希望を Copilot に伝えられます。コーディング規約、ライブラリ、コードに含めたいコメントの種類などを指定でき、関連性の高い提案やコード スニペットを得るのに役立ちます。リポジトリ全体、または特定の種類のファイルに対して instructions を作成できます。

Instruction ファイルには、次の 2 種類があります。

- `.github/copilot-instructions.md` は、リポジトリへのすべてのリクエストで Copilot に送信される単一の instruction ファイルです。ほとんどのチャットや CLI リクエストに関係する、プロジェクト全体の情報を記載します。技術スタック、構築するものの概要、ベスト プラクティス、全体に適用するガイダンスなどが該当します。
- `.github/instructions/*.instructions.md` は、特定のタスクやファイルの種類のために作成できます。TypeScript や Astro などの言語、UI コンポーネントの作成、ユニット テストの追加などのタスクに関するガイダンスを記載します。

> [!NOTE]
> IDE では、instruction ファイルは Copilot Chat のコード生成にのみ使われ、コード補完や次の編集候補には使われません。
>
> Copilot Chat、Copilot CLI、Copilot cloud agent は、コード生成時にリポジトリ レベルの instructions と `applyTo` frontmatter を持つ `*.instructions.md` ファイルの両方を使います。
>
> Copilot は AGENTS.md や CLAUDE.md など、他の標準形式の instruction ファイルも[サポートしています][custom-instructions-support]。

### Instruction ファイルを管理するためのベスト プラクティス

Instruction ファイルの作成に関する詳しい説明はこの演習の範囲外ですが、サンプル プロジェクトには代表的な構成例が含まれています。基本的には、次の点を意識します。

- `copilot-instructions.md` には、構築するものの説明、プロジェクト構成、全体に適用するコーディング規約など、プロジェクト全体のガイダンスを記載します。
- `*.instructions.md` には、ユニット テスト、Astro コンポーネント、データ レイヤーなどのファイルの種類や、特定のタスクに関する instructions を記載します。
- 自然な言葉を使い、明確なガイダンスを記載します。コードの良い例と悪い例を示します。

Instruction ファイルの構成にも、AI の使い方にも唯一の正解はありません。実際に試しながら、プロジェクトに合った方法を見つけてください。

> [!TIP]
> GitHub Copilot を使うプロジェクトには、十分な instruction ファイルを用意してください。このプロジェクトでは、[UI の更新][ui-instructions]や [Astro][astro-instructions]など、さまざまなタスク用のファイルがあります。
>
> Copilot に instruction ファイルを生成してもらうこともできます。画面ごとに方法は異なります。たとえば VS Code では **Configure Chat → Generate Agent Instructions**、Copilot CLI では `/init` を使います。各レッスンで該当する方法を説明します。
>
> テンプレートや出発点を探している場合は、instruction ファイル、カスタム エージェント、その他のリソースを集めた [awesome-copilot][awesome-copilot]を確認してください。

[ui-instructions]: https://github.com/github-samples/tailspin-toys/blob/main/.github/instructions/ui.instructions.md
[astro-instructions]: https://github.com/github-samples/tailspin-toys/blob/main/.github/instructions/astro.instructions.md
[awesome-copilot]: https://github.com/github/awesome-copilot
[custom-instructions-support]: https://docs.github.com/copilot/reference/custom-instructions-support

## このプロジェクトのカスタム instruction ファイルを確認する

まず、リポジトリに用意されているコアの `copilot-instructions.md` と、タスクごとの `*.instructions.md` ファイルを確認します。エディターまたは GitHub Web UI で開きます。

1. `.github/copilot-instructions.md` を開きます。
2. プロジェクトの概要と、**Agent notes**、**Code standards**、**Scripts**、**Repository Structure** などのセクションを確認します。**Code standards** の下には **GitHub Actions Workflows** の詳細なガイダンスもあります。これらは Copilot とのあらゆるやりとりに適用されます。
3. `.github/instructions` フォルダーを開きます。Astro ファイル、Drizzle データ レイヤー、テストなどの instructions を確認します。
4. `.github/instructions/unit-tests.instructions.md` を開き、先頭の `applyTo` フィールドを確認します。これはリポジトリ ルートからの相対 glob で、たとえば `**/*.test.ts` に一致する TypeScript テスト ファイルに適用されます。
5. このプロジェクトのユニット テスト作成用 instructions を確認します。
6. `.github/instructions/drizzle.instructions.md` を開き、末尾にある他の instruction ファイル（`unit-tests.instructions.md` など）や既存ファイルへのリンクを確認します。パスはリポジトリ ルートではなく instruction ファイルからの相対パスです。これにより、内容を小さく再利用可能なファイルに分け、Copilot が参照できる例を示せます。

> [!NOTE]
> `copilot-instructions.md` の **Code formatting requirements** セクションにはプロジェクトのコーディング規約が記載されていますが、コード内のドキュメントに関する規則はまだありません。次の手順で TSDoc doc comment とファイル先頭のコメント ヘッダーを追加します。

## 変更用のブランチを作成する

ベスト プラクティスに従い、変更用のブランチを作成します。

1. 前の演習で使った Codespace に戻ります。
2. <kbd>Control</kbd>+<kbd>`</kbd>（Mac）または <kbd>Ctrl</kbd>+<kbd>`</kbd>（Windows/Linux）を押して、新しいターミナルを開きます。
3. 新しいブランチを作成して切り替えます。

   ```bash
   git checkout -b custom-instructions
   ```

## instructions を更新する前に Copilot Chat を使う

> [!TIP]
> **Copilot Chat を開く**
>
> 以下の演習を始める前に Codespace に戻り、Copilot Chat パネルを開いて **New Chat** を選択し、新しい会話を始めます。モードとモデルの選択は演習によって異なります。必要な場合は各手順で説明します。

カスタム instructions の影響を確認するため、まず現在の instruction ファイルを使ってプロンプトを送信します。その後、instruction ファイルを更新し、同じプロンプトを再送信して違いを確認します。

1. 前の演習で開いたエディター タブを閉じ、Copilot が必要なコンテキストだけを使うようにします。
2. `src/lib/publishers.ts` を開き、helper を配置する場所を Copilot に示します。
3. Chat ビューの agent ドロップダウンから **Agent** を選び、ファイルの変更を適用できるようにします。

   ![Chat ビューの agent picker を示すスクリーンショット。](../../../_images/shared-chat-mode-selector.png)

4. 次のプロンプトを送信します。

   ```plaintext
   Create or update src/lib/publishers.ts with a data-access helper that returns a list of all publishers with the name and id for each. Apply the file changes.
   ```

5. Copilot はプロジェクトを調べてコードを更新します。helper ファイルとテストなど、複数のファイルが変更されることがあります。
6. 提案された helper が、最初の引数に `db` クライアントを取り、パブリッシャーの型付き配列を返す関数であることを確認します。これは `src/lib/*.ts` に適用される `.github/instructions/drizzle.instructions.md` のデータ レイヤー規約によるものです。
7. 提案されたコードに TSDoc doc comment とファイル レベルのコメント ヘッダーがないことを確認します。

> [!CAUTION]
> Copilot は確率的に動作するため、指示がなくても doc comment を追加することがあります。その場合も問題ありません。instructions の更新後に動作の一貫性が高まることがこの演習のポイントです。

## リポジトリ全体に適用する規則を追加する

`.github/copilot-instructions.md` は、Copilot にプロジェクト全体の情報を伝えるためのファイルです。コード提案の質を高めるため、リポジトリのコーディング規約を明記しましょう。

1. `.github/copilot-instructions.md` を開き直します。
2. **Code formatting requirements** セクションを探します。およそ 27 行目にあります。プロジェクトのコーディング規約は記載されていますが、コード内ドキュメントの規則がないため、生成された helper に doc comment がありませんでした。
3. 既存の規則の直後に、次の Markdown 行を追加し、ファイル コメント ヘッダーと TSDoc doc comment を指示します。

   ```markdown
   - Every exported function should have a TSDoc comment describing its purpose, parameters, and return value.
   - Before imports or any code, add a comment block to the file that explains its purpose.
   ```

4. `copilot-instructions.md` を保存します。

> [!TIP]
> 前のレッスンで確認したように、リポジトリ全体の規則には `.github/copilot-instructions.md` を、特定の言語、ファイルの種類、タスク向けの規則には `*.instructions.md` を使います。今回追加した doc comment の規則のような、プロジェクト全体の標準にはリポジトリ レベルのファイルが適しています。

## プロンプトを再実行して変化を確認する

1. Copilot Chat に戻り、**New Chat** を選択してコンテキストをクリアします。
2. `src/lib/publishers.ts` を再度開き、Copilot が正しいファイルに注目するようにします。
3. 先ほどと**同じプロンプト**を送信します。

   ```plaintext
   Create or update src/lib/publishers.ts with a data-access helper that returns a list of all publishers with the name and id for each. Apply the file changes.
   ```

4. 今度は、提案されたファイルの先頭に次のようなコメント ブロックがあることを確認します。

   ```typescript
   /**
    * Publisher data-access helpers for the Tailspin Toys Crowd Funding platform.
    * Provides functions to retrieve publisher information from the database.
    */
   ```

5. 生成された関数に次のような TSDoc コメントが含まれていることを確認します。

   ```typescript
   /**
    * Returns a list of all publishers with their id and name.
    *
    * @param db - The Drizzle database client.
    * @returns A promise that resolves to an array of publisher objects.
    */
   ```

新しいプロジェクト規則に従うよう Copilot を導き、次の演習で使うコードに適用できました。

## instructions をコミットしてブランチをプッシュする

Instruction ファイルもリポジトリの他のファイルと同様に、ソース管理で管理します。instructions とブランチをコミットしてリポジトリにプッシュしましょう。

1. <kbd>Control</kbd>+<kbd>`</kbd>（Mac）または <kbd>Ctrl</kbd>+<kbd>`</kbd>（Windows/Linux）を押して、新しいターミナル ウィンドウを開きます。
2. ターミナルで次を実行し、instructions と helper の変更が含まれていることを確認します。

   ```bash
   git status
   ```

3. ターミナルで instructions の更新と helper の土台に関する Copilot の変更をすべてステージしてコミットします。

   ```bash
   git add .github/copilot-instructions.md src/lib/publishers.ts
   # If git status shows additional supporting updates (for example tests), add those files too.
   git commit -m "Add doc comment standards and publishers helper foundation"
   ```

4. ターミナルからブランチをリポジトリにプッシュします。

   ```bash
   git push -u origin custom-instructions
   ```

## プルリクエストを作成してマージする

ブランチをプッシュしたら、バックログのドキュメント標準に関する issue と関連付けてプルリクエストを作成します。手動で行うこともできますが、プロジェクトに接続済みの GitHub ツールを使い、Copilot に issue を検索させ、issue をクローズする PR を作成してマージさせます。

> [!NOTE]
> この演習では初めて、Copilot に GitHub 上の操作を依頼します。プロジェクト テンプレートには GitHub ツールがすでに接続されています。Copilot が初めてツールを使うとき、VS Code で GitHub へのサインインを求められることがあります。画面の指示に従ってください。この接続の仕組み（Model Context Protocol）は後の演習で学びます。

1. Codespace 内で Copilot Chat を開きます。
2. <kbd>Control</kbd>+<kbd>Command</kbd>+<kbd>I</kbd>（Mac）または <kbd>Ctrl</kbd>+<kbd>Alt</kbd>+<kbd>I</kbd>（Windows/Linux）を押して Copilot Chat ビューを開き、agent picker で **Agent** が選択されていることを確認します。
3. instructions ファイルの更新に関する issue を見つけ、現在のブランチから PR を作成するよう Copilot に依頼します。PR には instructions の更新と publishers helper の土台の両方を記載します。

   ```
   Find the issue related to updating the instructions file. Create a new PR from the current branch, highlight that the PR closes that issue, and include that we also added the publishers helper foundation for the upcoming filtering work.
   ```

4. Copilot が issue を検索し、PR の作成を開始します。
5. Copilot に GitHub 操作を許可するよう求められたら、コマンドを確認して適切に **Allow** を選択します。
6. PR が作成されたら、次のプロンプトで PR をマージし、ローカル ブランチを `main` に戻します。

   ```
   Merge the PR into main. Then return to main locally, and pull the latest code so we are up to date.
   ```

7. Copilot に GitHub 操作とシェル コマンドの実行を許可するよう求められたら、コマンドを確認して適切に **Allow** を選択します。

GitHub Copilot を使ってプルリクエストを作成し、マージできました。

## まとめと次のステップ

このプロジェクトで Copilot が instruction ファイルからコンテキストを得る方法を確認し、VS Code の Copilot Chat で次のことを行いました。

- 既存の instructions を使ってコード生成プロンプトを送信し、Copilot の出力を確認しました。
- `.github/copilot-instructions.md` に新しい規則を追加しました。
- 同じプロンプトを再実行し、生成されたコードに新しい規則が反映される様子を確認しました。
- 次の演習で利用できるよう、instructions の更新と helper の土台を `main` にコミットしました。

次は [agent mode][next-lesson]で instructions を使い、コードベース全体にわたる新機能を Copilot に追加させます。

## リソース

- [GitHub Copilot 用の instruction ファイル][instruction-files]
- [カスタム instructions 作成のベスト プラクティス][instructions-best-practices]
- [Copilot 向けのカスタム instructions を改善する 5 つのヒント][copilot-instructions-five-tips]
- [GitHub Copilot の個人用カスタム instructions][personal-instructions]
- [Awesome Copilot — instruction ファイルなどのリソース集][awesome-copilot]

[previous-lesson]: ../0-prerequisites/
[next-lesson]: ../2-agent-mode/
[instruction-files]: https://code.visualstudio.com/docs/copilot/copilot-customization
[instructions-best-practices]: https://docs.github.com/enterprise-cloud@latest/copilot/using-github-copilot/coding-agent/best-practices-for-using-copilot-to-work-on-tasks#adding-custom-instructions-to-your-repository
[personal-instructions]: https://docs.github.com/copilot/customizing-copilot/adding-personal-custom-instructions-for-github-copilot
[copilot-instructions-five-tips]: https://github.blog/ai-and-ml/github-copilot/5-tips-for-writing-better-custom-instructions-for-copilot/

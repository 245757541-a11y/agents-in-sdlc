---
title: "演習 1 - カスタム instructions（Cloud agent）"
authors:
  - geektrainer
lastUpdated: 2026-06-30
---

[← 前のレッスン：前提条件][previous-lesson] · [次のレッスン：Copilot cloud agent →][next-lesson]

生成 AI を使うときは、コンテキストが重要です。タスクを特定の方法で進める必要がある場合や、Copilot に知っておいてほしい背景情報がある場合は、そのコンテキストを参照できるようにします。[Instruction ファイル][instruction-files]を使うと、Copilot に作業内容だけでなく、作業方法も伝えられます。

この演習では、次のことを行います。

- リポジトリのカスタム instructions とパスを対象にした instruction ファイルを通じて、プロジェクト固有のコンテキスト、コーディング ガイドライン、ドキュメント標準が Copilot にどのように伝わるかを確認します。
- `.github/copilot-instructions.md` にリポジトリ全体に適用する規則を追加します。

> [!NOTE]
> VS Code や CLI のハーネスとは異なり、この演習では instructions 更新前後のプロンプトを比較しません。Copilot cloud agent は GitHub issue を使って非同期に動作するため、リアルタイムで並べて効果を示すのが難しいためです。このハーネスの後半で、cloud agent が作成したプルリクエストをレビューするときに、instruction ファイルの影響を確認します。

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

このリポジトリに用意された instruction ファイルを確認します。コアの `copilot-instructions.md` と、タスクごとの `*.instructions.md` ファイルがあります。エディターまたは GitHub Web UI で開きます。

1. `.github/copilot-instructions.md` を開きます。
2. プロジェクトの概要と、**Agent notes**、**Code standards**、**Scripts**、**Repository Structure** などのセクションを確認します。**Code standards** の下には **GitHub Actions Workflows** の詳細なガイダンスもあります。これらは Copilot とのあらゆるやりとりに適用されます。
3. `.github/instructions` フォルダーを開きます。Astro ファイル、Drizzle データ レイヤー、テストなどの instructions を確認します。
4. `.github/instructions/unit-tests.instructions.md` を開き、先頭の `applyTo` フィールドを確認します。これはリポジトリ ルートからの相対 glob で、たとえば `**/*.test.ts` に一致する TypeScript テスト ファイルに適用されます。
5. このプロジェクトのユニット テスト作成用 instructions を確認します。
6. `.github/instructions/drizzle.instructions.md` を開き、末尾にある他の instruction ファイル（`unit-tests.instructions.md` など）や既存ファイルへのリンクを確認します。パスはリポジトリ ルートではなく instruction ファイルからの相対パスです。これにより、内容を小さく再利用可能なファイルに分け、Copilot が参照できる例を示せます。

> [!NOTE]
> `copilot-instructions.md` の **Code formatting requirements** セクションにはプロジェクトのコーディング規約が記載されていますが、コード内のドキュメントに関する規則はまだありません。次の手順で TSDoc doc comment とファイル先頭のコメント ヘッダーを追加します。

## 新しいリポジトリ標準を追加する

ここで行う唯一の編集として、コード内に TSDoc doc comment とファイル レベルのコメント ヘッダーを追加するプロジェクト全体の規則を設定します。後でこのハーネスで issue を割り当てると、cloud agent がこの規則を使います。

編集の前に、作業用のブランチを作成します。cloud agent は issue の対象ブランチにある instructions を読みますが、変更をきれいにコミットするためにもブランチを使います。

1. Codespace のターミナルで、新しいブランチを作成して切り替えます。

   ```bash
   git checkout -b custom-instructions-cloud
   ```

前に説明したように、`.github/copilot-instructions.md` は Copilot にプロジェクト全体の情報を伝えるためのファイルです。コード提案の質を高めるため、リポジトリのコーディング規約を明記しましょう。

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

## instruction の更新をコミット、プッシュ、マージする

Cloud agent は、issue の対象ブランチにある instruction ファイルを読み込みます。次の演習で issue を Copilot に割り当てると、Copilot は `main` からブランチを作成します。そのため、cloud agent が更新した instructions を使えるように、変更を `main` にマージする必要があります。

1. ステージしてコミットします。

   ```bash
   git add .github/copilot-instructions.md
   git commit -m "Add doc comment and file-header standards to copilot instructions"
   ```

2. ブランチをプッシュします。

   ```bash
   git push -u origin custom-instructions-cloud
   ```

3. github.com で `custom-instructions-cloud` から `main` へのプルリクエストを作成し、マージします。次の演習で割り当てる issue を cloud agent が処理するときに、更新した instructions が使われます。

> [!TIP]
> このワークショップで `main` に直接作業したい場合は、ブランチの作成を省略して `main` に直接コミットしてもかまいません。ブランチを使うのは、実際のプロジェクトでの作業方法を体験するためです。

## まとめと次のステップ

このプロジェクトで Copilot が instruction ファイルからコンテキストを得る方法を確認し、`.github/copilot-instructions.md` にリポジトリ全体の規則を追加しました。残りのハーネスで cloud agent が作成するプルリクエストに、その規則がどのように反映されるかを確認します。

次は [Copilot cloud agent に最初の issue を割り当て][next-lesson]ます。

## リソース

- [GitHub Copilot の instruction ファイル][instruction-files]
- [カスタム instructions 作成のベスト プラクティス][instructions-best-practices]
- [Copilot 向けのカスタム instructions を改善する 5 つのヒント][copilot-instructions-five-tips]
- [Awesome Copilot — instruction ファイルなどのリソース集][awesome-copilot]

[previous-lesson]: ../0-prerequisites/
[next-lesson]: ../2-cloud-agent/
[instruction-files]: https://docs.github.com/copilot/customizing-copilot/about-customizing-github-copilot-chat-responses
[instructions-best-practices]: https://docs.github.com/enterprise-cloud@latest/copilot/using-github-copilot/coding-agent/best-practices-for-using-copilot-to-work-on-tasks#adding-custom-instructions-to-your-repository
[copilot-instructions-five-tips]: https://github.blog/ai-and-ml/github-copilot/5-tips-for-writing-better-custom-instructions-for-copilot/

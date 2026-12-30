---
title: "演習 4 - エージェントを監視して管理する"
authors:
  - geektrainer
lastUpdated: 2026-06-30
---

直前のいくつかの演習で、Copilot cloud agent にユーザー体験の改善や機能追加に関する 3 つのタスクを依頼しました。cloud agent は非同期かつ自律的に動作しますが、タスクを監視することも重要です。

cloud agent に割り当てたタスクを管理する方法はいくつかあります。GitHub.com の[agents ページ][agents-page]もその 1 つです。この mission control では、開いているプルリクエスト（PR）を持つエージェントのタスクを確認できます。実行された操作を調べたり、進行中のセッションに指示を追加したりできます。

このレッスンでは、次のことを行います。

- agents ページで cloud agent のタスクを監視します。
- 実行中のセッションに指示を追加し、機能を追加で依頼します。

## シナリオ

エージェントに高コントラスト モードを作成するよう依頼した後、チームはライト モードも追加したいと考えました。すでにサイトのスタイルと切り替え機能を更新しているため、ライト モードも含めるのが自然です。エージェントの作業に指示を追加し、高コントラストに加えてライト モードも実装させます。

## Copilot cloud agent のタスクを確認する

Copilot cloud agent に割り当てたタスクの現在の状態を確認しましょう。

1. [Copilot agents ページ](https://github.com/copilot/agents)を開きます。
2. メイン ペインと左ペインの両方に表示されるタスク一覧を確認します。割り当てたタスクには、次のようなものが含まれています。
    - コードベースのドキュメントの更新。
    - ゲームを変更する API の生成。
    - Web サイトへの高コントラスト モードの追加。
3. 実行中のタスクを選択し、Copilot が実行した作業を確認します。次のような操作が含まれることがあります。
    - リポジトリからのコードのチェックアウト。
    - Copilot が作業する環境の作成。
    - MCP サーバーのセットアップ。
    - 割り当てられたタスクを完了するためのさまざまな手順の実行。

> [!NOTE]
> 表示される手順は、Copilot の作業状況や採用した方法によって異なります。

4. 右側に表示されるプルリクエスト（PR）ペインも確認します。ここから PR と変更ファイルを確認し、進行状況を監視できます。

## cloud agent の作業に指示を追加する

実行中のタスクを確認したので、高コントラスト モードの作業中にライト モードの切り替え機能も追加するよう Copilot に依頼しましょう。

1. 高コントラスト モードを追加するセッションを選択します。表示されるタイトルは Copilot が付けた名前や作業状況によって異なります。

    ![mission control に表示されたアクセシビリティ セッション](../../../_images/ex6-accessibility-session.png)

2. セットアップが完了し、作業が始まったことを示すメッセージが表示されるまで、数分間セッションを確認します。
3. **Steer active session while Copilot is working** ダイアログに次のプロンプトを入力します。

    ```plaintext
    While we are working on a high contrast mode, let's also add a light mode. There should be a switch for this mode as well where users can select their desired display mode.
    ```

    ![エージェント ページの Copilot タスクで、作業中のセッションに指示を追加するダイアログを示すスクリーンショット](../../../_images/ex6-steer-cloud-agent-task.png)

4. <kbd>Enter</kbd> を押してプロンプトを送信します。
5. Copilot がプロンプトを受け取り、作業に反映することを確認します。

## Copilot に作業を続けてもらう

前回と同様に、Copilot は更新されたタスクに取り組みます。メッセージを送信した時点で実行中の手順が終わると、追加の依頼が作業に取り込まれます。

これにも数分かかるため、これまでに学んだことを振り返りましょう。

## まとめと次のステップ

このレッスンでは、Copilot cloud agent のタスクを監視して指示を追加するための中心的な場所である Copilot agents ページを確認しました。この mission control では、進行中および完了したタスクを追跡し、実行中の作業をレビューし、タスクの範囲を変更したりガイダンスを追加したりできます。

このレッスンでは、次のことを行いました。

- mission control と agents ページを使い、cloud agent のタスクを監視しました。
- 実行中のセッションに指示を追加し、機能を依頼しました。

Copilot がアクセシビリティ機能を実装している間に、Copilot が作成した[プルリクエストを反復改善][next-lesson]しましょう。

## リソース

- [Copilot agents ページ][agents-page]
- [カスタム エージェントについて][custom-agents]

---

| [← 前のレッスン：カスタム エージェント][previous-lesson] | [次のレッスン：Copilot の作業を反復改善する →][next-lesson] |
|:--|--:|

[previous-lesson]: ../3-custom-agents/
[next-lesson]: ../5-iterating/
[agents-page]: https://github.blog/changelog/2025-07-03-agents-page-for-copilot-coding-agent-in-public-preview
[custom-agents]: https://docs.github.com/copilot/concepts/agents/cloud-agent/about-custom-agents

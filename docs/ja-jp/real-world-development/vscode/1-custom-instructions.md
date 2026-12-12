---
title: "演習 1 - カスタム指示 (VS Code)"
authors:
  - geektrainer
lastUpdated: 2026-06-30
---

[← 前のレッスン: 前提条件][previous-lesson] · [次のレッスン: エージェントモード →][next-lesson]

生成 AI を使うときは、コンテキストが重要です。タスクを特定の方法で進める必要がある場合や、Copilot に知っておいてほしい背景情報がある場合は、そのコンテキストを参照できるようにします。Copilot と特定のコンテキストを共有する方法はいくつかあります。中でも重要なのは、コード生成の指針を伝える[指示ファイル][instruction-files]です。

この演習では、次のことを行います。

- リポジトリのカスタム指示とパス別の指示ファイルを使って、プロジェクト固有のコンテキスト、コーディングガイドライン、ドキュメントの基準が Copilot に適用される仕組みを確認します。
- 現在の指示を適用した状態で、絞り込み機能の最初のデータ部分 (パブリッシャーヘルパー) を生成します。
- `.github/copilot-instructions.md` に、リポジトリ全体に適用する新しい基準を追加します。
- 同じプロンプトを再実行し、生成コードが新しい基準に従うことを確認します。
- 指示の変更と絞り込み機能の一部を `main` にコミットし、次の演習で Copilot が最新のガイダンスを使えるようにします。

> [!CAUTION]
> 生成コードが設定した基準と異なる場合があります。Copilot は確率的に動作します。この演習では、指示を更新した後に動作がどのように変化するかを確認します。生成結果の文字列を完全に一致させることが目的ではありません。

## 指示ファイル

### シナリオ

Tailspin Toys には、開発手法に関するガイドラインと要件があります。

- データレイヤーには、必ずユニットテストを用意します。
- UI はダークモードを採用し、現代的な印象にします。
- コードのドキュメントには TSDoc のコメントを使います。
- 各ファイルの先頭に、ファイルの目的を説明するコメントブロックを追加します。

指示ファイルを使って Copilot に必要な情報を提供し、これらの開発手法に沿ってタスクを進められるようにします。

### カスタム指示

カスタム指示を使うと、コーディングスタイルや要件などのコンテキストを Copilot に伝えられます。使用するライブラリや規約、コードコメントの書き方などを指定することで、より適切な提案やコードスニペットを得られます。リポジトリ全体に適用する指示も、特定のファイル形式やタスクに限る指示も作成できます。

指示ファイルには次の 2 種類があります。

- `.github/copilot-instructions.md` は、リポジトリに対する**すべての**リクエストで Copilot に送られる単一の指示ファイルです。技術スタック、開発する内容の概要、ベストプラクティス、全体に適用するガイダンスなど、Copilot へのほとんどのチャットや CLI リクエストに関係する情報を記載します。
- `.github/instructions/*.instructions.md` ファイルには、特定の言語 (TypeScript や Astro など)、UI コンポーネントの作成、ユニットテストの作成などのタスクに適用するガイドラインを記載します。

> [!NOTE]
> IDE では、指示ファイルは Copilot Chat のコード生成にのみ使われ、コード補完や次の編集候補には使われません。
>
> Copilot Chat、Copilot CLI、Copilot cloud agent は、コードを生成するときにリポジトリレベルの指示と `applyTo` frontmatter を持つ `*.instructions.md` ファイルの両方を使います。
>
> Copilot は AGENTS.md や CLAUDE.md など、ほかの形式の指示ファイルも[サポートしています][custom-instructions-support]。

### 指示ファイルを管理するためのベストプラクティス

指示ファイルの作成方法を詳しく扱うのは、このワークショップの範囲外です。ただし、サンプルプロジェクトには代表的な方法が示されています。大まかな指針は次のとおりです。

- `copilot-instructions.md` には、作成する内容、プロジェクトの構造、全体的なコーディング基準など、プロジェクト全体に関する情報を記載します。
- `*.instructions.md` ファイルには、ユニットテスト、Astro コンポーネント、データレイヤーなどのファイル形式や特定のタスクに関する指示を記載します。
- 自然な言葉を使い、明確なガイダンスを記載します。コードをどのように書くべきか、または書くべきでないかの例も含めます。

指示ファイルの作成方法も、AI の使い方と同じように一通りではありません。プロジェクトで試しながら、自分たちに合った方法を見つけてください。

> [!TIP]
> GitHub Copilot を使うプロジェクトには、十分に整備された指示ファイルを用意してください。このプロジェクトの例には、[UI の更新][ui-instructions]や [Astro][astro-instructions]など、さまざまなタスク向けのファイルがあります。
>
> Copilot に指示ファイルを作成してもらうこともできます。方法は利用する環境によって異なります (例: VS Code の **Configure Chat → Generate Agent Instructions**、Copilot CLI の `/init`)。このハーネスで関係する場合は、各レッスンで説明します。
>
> テンプレートや出発点を探している場合は、指示ファイル、カスタムエージェントなどが集められたリポジトリ [awesome-copilot][awesome-copilot]を確認してください。

[ui-instructions]: https://github.com/github-samples/tailspin-toys/blob/main/.github/instructions/ui.instructions.md
[astro-instructions]: https://github.com/github-samples/tailspin-toys/blob/main/.github/instructions/astro.instructions.md
[awesome-copilot]: https://github.com/github/awesome-copilot
[custom-instructions-support]: https://docs.github.com/copilot/reference/custom-instructions-support

## このプロジェクトのカスタム指示ファイルを確認する

このリポジトリには、中心となる `copilot-instructions.md` と、タスク別の `*.instructions.md` ファイルが用意されています。GitHub の Web UI またはエディターで開いて確認します。

1. `.github/copilot-instructions.md` を開きます。
2. プロジェクトの簡潔な説明や **Agent notes**、**Code standards**、**Scripts**、**Repository Structure** などのセクションを確認します。**Code standards** の中には、**GitHub Actions Workflows** のガイダンスもあります。これらの指示は Copilot とのあらゆるやり取りに適用されます。
3. `.github/instructions` フォルダーを開きます。Astro ファイル、Drizzle データレイヤー、テストなどの指示があります。
4. `.github/instructions/unit-tests.instructions.md` を開き、先頭の `applyTo` フィールドを確認します。このフィールドはリポジトリのルートからの glob を指定します。たとえば `**/*.test.ts` に一致する TypeScript のテストファイルに適用されます。
5. このプロジェクトのユニットテストを作成するための指示を確認します。
6. `.github/instructions/drizzle.instructions.md` を開き、最後までスクロールします。`unit-tests.instructions.md` などの指示ファイルや、プロジェクト内の既存ファイルへのリンクがあります。大きな指示を再利用できる小さなファイルに分け、Copilot が参照できる例を示せます (パスはリポジトリのルートではなく、指示ファイルからの相対パスです)。

> [!NOTE]
> `copilot-instructions.md` の **Code formatting requirements** セクションにはプロジェクトのコーディング基準が記載されていますが、コード内のドキュメントはまだ求めていません。次の手順で、TSDoc コメントとファイルヘッダーのルールを追加します。

## 変更用ブランチを作成する

ベストプラクティスに従い、変更用のブランチを作成します。

1. 前の演習で使用した Codespace に戻ります。
2. <kbd>Control</kbd>+<kbd>`</kbd> (Mac) または <kbd>Ctrl</kbd>+<kbd>`</kbd> (Windows/Linux) を押して、新しいターミナルを開きます。
3. ブランチを作成して切り替えます。

   ```bash
   git checkout -b custom-instructions
   ```

## 指示を更新する前に Copilot Chat を使う

> [!TIP]
> **Copilot Chat を開く**
>
> 次の演習を始める前に Codespace に戻り、Copilot Chat パネルを開いて **New Chat** を選択し、新しい会話を始めます。モードとモデルの選択は演習によって異なります。必要な場合は各手順で説明します。

現在の指示ファイルを使ったプロンプトを Copilot に送り、カスタム指示の影響を確認します。その後、指示を更新して同じプロンプトを再送信します。

1. 前の演習のエディタータブをすべて閉じ、Copilot が必要なコンテキストだけを参照するようにします。
2. Copilot がヘルパーの配置場所を把握できるように `src/lib/publishers.ts` を開きます。
3. Chat ビューのエージェントドロップダウンで **Agent** を選択し、Copilot がファイルを変更できるようにします。

   ![Chat ビューのエージェント選択メニュー](../../../_images/shared-chat-mode-selector.png)

4. 次のプロンプトを送信します。

   ```plaintext
   Create or update src/lib/publishers.ts with a data-access helper that returns a list of all publishers with the name and id for each. Apply the file changes.
   ```

5. Copilot がプロジェクトを調べて、ヘルパーファイルとテストなどを更新します。
6. 提案されたヘルパーが、型付けされた関数であり、最初の引数に `db` クライアントを受け取り、型付けされたパブリッシャーの配列を返すことを確認します。これは `src/lib/*.ts` に適用される `.github/instructions/drizzle.instructions.md` のデータレイヤー規約に基づいています。
7. 提案されたコードには TSDoc コメントとファイルレベルのコメントヘッダーが**ない**ことを確認します。

> [!CAUTION]
> Copilot は確率的に動作するため、指示がなくてもドキュメントコメントを追加する場合があります。その場合も問題ありません。この演習では、指示を更新した後に一貫性が向上することを確認します。

## リポジトリ全体に適用する基準を追加する

`.github/copilot-instructions.md` は、プロジェクト全体の情報を Copilot に提供します。コードの提案を改善するため、リポジトリのコーディング基準を記載します。

1. `.github/copilot-instructions.md` を開き直します。
2. 27 行目付近にある **Code formatting requirements** セクションを探します。コーディング基準は記載されていますが、コード内のドキュメントに関するルールがありません。
3. 既存の基準の直後に、ファイルヘッダーと TSDoc コメントを追加する次の Markdown を追加します。

   ```markdown
   - Every exported function should have a TSDoc comment describing its purpose, parameters, and return value.
   - Before imports or any code, add a comment block to the file that explains its purpose.
   ```

4. `copilot-instructions.md` を保存します。

> [!TIP]
> 前のレッスンで見たように、指示ファイルはリポジトリレベル (`.github/copilot-instructions.md`) に置いて全体に適用することも、特定の言語、ファイル形式、タスクに応じた `*.instructions.md` ファイルにすることもできます。追加したドキュメントコメントのルールのようなプロジェクト全体の基準は、リポジトリレベルのファイルに記載します。

## プロンプトを再実行して変化を確認する

1. Copilot Chat に戻り、**New Chat** を選択して会話を新しくします。
2. `src/lib/publishers.ts` を選択し、Copilot が正しいファイルを参照するようにします。
3. 前と**同じプロンプト**を送信します。

   ```plaintext
   Create or update src/lib/publishers.ts with a data-access helper that returns a list of all publishers with the name and id for each. Apply the file changes.
   ```

4. 提案されたファイルの先頭に、次のようなコメントブロックが追加されていることを確認します。

   ```typescript
   /**
    * Publisher data-access helpers for the Tailspin Toys Crowd Funding platform.
    * Provides functions to retrieve publisher information from the database.
    */
   ```

5. 提案された関数に、次のような TSDoc コメントが含まれていることを確認します。

   ```typescript
   /**
    * Returns a list of all publishers with their id and name.
    *
    * @param db - The Drizzle database client.
    * @returns A promise that resolves to an array of publisher objects.
    */
   ```

Copilot に新しいプロジェクト基準を適用させ、次の演習で使うコードに反映できました。

## 指示をコミットしてブランチをプッシュする

指示ファイルもリポジトリのほかのファイルと同じように、ソース管理で管理します。変更をコミットしてブランチをリポジトリにプッシュします。

1. <kbd>Control</kbd>+<kbd>`</kbd> (Mac) または <kbd>Ctrl</kbd>+<kbd>`</kbd> (Windows/Linux) を押し、新しいターミナルを開きます。
2. ターミナルで次のコマンドを実行し、指示とヘルパーの変更を確認します。

   ```bash
   git status
   ```

3. 指示の更新とヘルパーの基礎部分について、Copilot が変更したすべてのファイルをステージしてコミットします。

   ```bash
   git add .github/copilot-instructions.md src/lib/publishers.ts
   # git status にテストなどの追加ファイルが表示された場合は、それらも追加します。
   git commit -m "Add doc comment standards and publishers helper foundation"
   ```

4. ブランチをリポジトリにプッシュします。

   ```bash
   git push -u origin custom-instructions
   ```

## プルリクエストを作成してマージする

ブランチをプッシュしたら、バックログのドキュメント基準に関する Issue に関連付けてプルリクエストを作成します。GitHub ツールがプロジェクトに接続されているため、Copilot に Issue を探し、Issue をクローズする PR を作成してマージするよう依頼できます。

> [!NOTE]
> Copilot が GitHub 上で操作するのはこの演習が初めてです。プロジェクトテンプレートには GitHub ツールがすでに設定されていますが、初めて使うときに VS Code から GitHub へのサインインを求められる場合があります。画面の指示に従って許可してください。後の演習では、この接続 (Model Context Protocol) の仕組みを学びます。

1. Codespace 内で Copilot Chat を開きます。
2. <kbd>Control</kbd>+<kbd>Command</kbd>+<kbd>I</kbd> (Mac) または <kbd>Ctrl</kbd>+<kbd>Alt</kbd>+<kbd>I</kbd> (Windows/Linux) を押して Copilot Chat ビューを開き、エージェント選択で **Agent** が選択されていることを確認します。
3. 指示ファイルの更新に関する Issue を探し、現在のブランチから PR を作成するよう Copilot に依頼します。指示の更新と、今後の絞り込み作業に使うパブリッシャーヘルパーの基礎部分の両方を説明に含めます。

   ```
   Find the issue related to updating the instructions file. Create a new PR from the current branch, highlight that the PR closes that issue, and include that we also added the publishers helper foundation for the upcoming filtering work.
   ```

4. Copilot が Issue を探して PR を作成するまで待ちます。
5. GitHub の操作を許可するよう求められたら、コマンドを確認して、適切な場合に **Allow** を選択します。
6. PR が作成されたら、次のプロンプトを使って、PR をマージしローカルのブランチを `main` に戻すよう Copilot に依頼します。

   ```
   Merge the PR into main. Then return to main locally, and pull the latest code so we are up to date.
   ```

7. GitHub 操作とシェルコマンドの実行を許可するよう求められたら、内容を確認して **Allow** を選択します。

GitHub Copilot の支援でプルリクエストを作成し、マージできました。

## まとめと次のステップ

Copilot が指示ファイルからコンテキストを取得する仕組みを確認し、Copilot Chat で次のことを行いました。

- 既存の指示を使ったコード生成プロンプトを送り、提案を確認しました。
- `.github/copilot-instructions.md` に、リポジトリ全体の新しい基準を追加しました。
- 同じプロンプトを再実行し、提案コードが新しい基準に従うことを確認しました。
- 指示の変更とヘルパーの基礎部分を `main` にコミットし、次の演習で利用できるようにしました。

次は[エージェントモード][next-lesson]で、コードベース全体に機能を追加するときに指示を活用します。

## リソース

- [GitHub Copilot のカスタム指示ファイル][instruction-files]
- [カスタム指示を作成するためのベストプラクティス][instructions-best-practices]
- [Copilot のカスタム指示を改善する 5 つのヒント][copilot-instructions-five-tips]
- [GitHub Copilot の個人用カスタム指示][personal-instructions]
- [Awesome Copilot — 指示ファイルなどのリソース集][awesome-copilot]

[previous-lesson]: ../0-prerequisites/
[next-lesson]: ../2-agent-mode/
[instruction-files]: https://code.visualstudio.com/docs/copilot/copilot-customization
[instructions-best-practices]: https://docs.github.com/enterprise-cloud@latest/copilot/using-github-copilot/coding-agent/best-practices-for-using-copilot-to-work-on-tasks#adding-custom-instructions-to-your-repository
[personal-instructions]: https://docs.github.com/copilot/customizing-copilot/adding-personal-custom-instructions-for-github-copilot
[copilot-instructions-five-tips]: https://github.blog/ai-and-ml/github-copilot/5-tips-for-writing-better-custom-instructions-for-copilot/

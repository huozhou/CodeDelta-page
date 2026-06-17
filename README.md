<div align="center">

# CodeDelta

**Review every AI edit in a dedicated read-only panel — then share commits for fast, comment-driven code review.**

[English](#english) · [简体中文](#简体中文) · [日本語](#日本語) · [한국어](#한국어) · [Español](#español)

![CodeDelta in action](https://huozhou.github.io/CodeDelta-page/assets/codedelta-demo.gif)

_Review every AI edit in a dedicated panel — Keep or Undo, one block at a time._

![CodeDelta code review](https://huozhou.github.io/CodeDelta-page/assets/codedelta-review-demo.gif)

_Share commits for review — read-only, line-by-line diffs with inline comments, across repositories. (demo coming soon)_

</div>

---

## English

### Stay in control of AI-generated code

AI coding agents like **Codex** and **Claude Code** are fast — but fast isn't the same as correct. A flipped condition or a dropped guard clause can slip in unnoticed and reach production.

**CodeDelta gives every AI edit its own review space.** Instead of painting changes all over the file you're working in, it opens a clean, **read-only Review panel** where you read each change in context and consciously **Keep** or **Undo** it — one block at a time. The agent writes the code; you stay in the loop and decide what stays.

### Why a dedicated panel?

Most review tooling lives *inside* your editor — decorations, gutter markers, and ghost text layered onto the very file you're editing. It works, but it's noisy and gets in the way. CodeDelta keeps review and editing apart: **your real editor stays untouched**, and every change is reviewed in its own panel. When you actually want to edit, one click takes you to the real file.

### Highlights

- **A read-only Review panel** — review never touches your working file. Want to edit? One click on **Edit** opens the real editor.
- **The whole file, in context** — see the entire file with changes highlighted in a familiar code-diff style (green/red lines, side bars, +/− markers), not just scattered fragments.
- **Keep or Undo per change block** — floating Keep/Undo chips sit right next to each change. Handle a single block, a whole file, or everything at once.
- **One file at a time** — click a file in the Changes list and land right on its first change; move between changes from the panel's toolbar.
- **Works with any agent** — no hooks, no setup. If a tool writes to disk, CodeDelta catches it.
- **On by default** — review starts automatically; toggle it anytime from the status bar.

### Get started

1. Install CodeDelta — review starts automatically.
2. Let your AI agent edit the project.
3. Open the Review panel, read each change, and click **Keep** or **Undo**.

### Also: lightweight code review

Beyond reviewing AI edits, CodeDelta turns your local commits into a shareable review — no server, no upload.

- **Share commits as one link** — pick commits, even across multiple repositories, and copy a single review link for your teammates.
- **Read-only, line-by-line** — the reviewer opens the link and reads the diff file by file, grouped by repository, in full context.
- **Inline comments** — leave comments on any line, just like a pull-request review.
- **Server-less by design** — the link only carries repository IDs and commit SHAs; the diff is rebuilt from the reviewer's own clone, so your code never leaves your machines.

---

## 简体中文

### 掌控 AI 生成的每一行代码

**Codex**、**Claude Code** 这类 AI 编程助手很快，但快不等于对。一个写反的条件、一句被删掉的判断，都可能悄悄溜进代码、最终带到线上。

**CodeDelta 为每一处 AI 改动准备了一块专属的审查空间。** 它不会把改动涂满你正在编辑的文件，而是打开一个干净的**只读 Review 面板**，让你在上下文中读懂每个改动，并逐块主动选择**保留（Keep）**或**撤销（Undo）**。AI 负责写代码，你来决定哪些能留下。

### 为什么用独立面板？

大多数审查工具是把标记画进你的编辑器——装饰、行号槽标记、行间幽灵文本，全都叠在你正在编辑的那份文件上。能用，但很吵、很碍事。CodeDelta 把审查和编辑彻底分开：**你的真实编辑器保持原样**，所有改动都在独立面板里审查；真要动手改时，一键就能跳进原文件。

### 核心亮点

- **只读 Review 面板** —— 审查全程不碰你正在用的文件。想改？点一下 **Edit** 就进入真正的编辑器。
- **整份文件、带上下文** —— 展示完整文件，改动以熟悉的代码 diff 风格高亮（绿/红整行、侧边色条、+/− 标记），而不是零碎的片段。
- **按改动块保留或撤销** —— 悬浮的 Keep/Undo 贴片就在每处改动旁边，可处理单个块、整个文件，或一次性全部。
- **一次只看一个文件** —— 在改动列表点某个文件，直接落到它的第一处改动；用面板顶部工具栏在改动之间跳转。
- **兼容任何 Agent** —— 无需 hook、无需配置，只要工具写入磁盘，CodeDelta 就能捕获。
- **默认开启** —— 审查会自动开始，可随时从状态栏开关。

### 快速上手

1. 安装 CodeDelta，审查自动开启。
2. 让你的 AI 助手修改项目。
3. 打开 Review 面板，读懂每个改动，点击 **Keep** 或 **Undo**。

### 另外：轻量级代码评审（Code Review）

除了审查 AI 改动，CodeDelta 还能把你本地的提交（commit）变成一个可分享的评审——无需服务器、无需上传。

- **多个提交打包成一个链接** —— 选择若干提交（可跨多个仓库），复制出一条评审链接发给同事。
- **只读、逐行查看** —— 对方打开链接后，按仓库分组、逐个文件、带完整上下文地阅读 diff。
- **行内评论** —— 可在任意一行留下评论，就像 Pull Request 评审一样。
- **天生无服务器** —— 链接里只带仓库 ID 和提交 SHA，diff 由对方本地的克隆重建，你的代码永远不会离开你们的机器。

---

## 日本語

### AI が生成したコードを、あなたの手で確認

**Codex** や **Claude Code** などの AI コーディングエージェントは高速ですが、速いことと正しいことは別物です。反転した条件式や削除されたガード節が、気づかぬうちに本番環境まで届くこともあります。

**CodeDelta は、すべての AI 編集に専用のレビュー空間を与えます。** 編集中のファイルに変更を塗り重ねるのではなく、クリーンな**読み取り専用のレビューパネル**を開き、各変更を文脈の中で読み、ブロック単位で **Keep（保持）** か **Undo（取り消し）** を意識的に選べます。コードを書くのは AI、何を残すかを決めるのはあなたです。

### なぜ専用パネルなのか？

多くのレビューツールはエディター*の中*に存在します。装飾、ガターのマーカー、ゴーストテキストが、まさに編集中のファイルに重ねられます。機能はしますが、雑然として邪魔になります。CodeDelta はレビューと編集を切り離します。**本物のエディターはそのまま**で、すべての変更は専用パネルでレビュー。実際に編集したくなったら、ワンクリックで本物のファイルへ。

### 主な特長

- **読み取り専用のレビューパネル** —— レビューは作業中のファイルに一切触れません。編集したい？ **Edit** をクリックすれば本物のエディターが開きます。
- **ファイル全体を文脈つきで** —— 変更を慣れ親しんだコード diff スタイル（緑/赤の行、サイドバー、+/− マーカー）でハイライトしたファイル全体を表示。断片だけではありません。
- **変更ブロックごとに Keep か Undo** —— 浮かぶ Keep/Undo チップが各変更のすぐ隣に。1 つのブロック、ファイル全体、またはすべてを一括で処理。
- **一度に 1 ファイル** —— 変更リストでファイルをクリックすると、その最初の変更に直行。パネルのツールバーで変更間を移動。
- **あらゆるエージェントに対応** —— フックも設定も不要。ディスクに書き込めば CodeDelta が検知します。
- **デフォルトで有効** —— レビューは自動で開始。ステータスバーからいつでも切り替え可能。

### 使い方

1. CodeDelta をインストール —— レビューは自動で始まります。
2. AI エージェントにプロジェクトを編集させます。
3. レビューパネルを開き、各変更を読んで **Keep** または **Undo** をクリック。

### さらに：軽量なコードレビュー

AI 編集のレビューだけでなく、CodeDelta はローカルのコミットを共有可能なレビューに変えます —— サーバー不要、アップロード不要。

- **複数コミットを 1 本のリンクに** —— コミットを（複数リポジトリにまたがっても）選んで、チーム向けに 1 つのレビューリンクをコピー。
- **読み取り専用・行単位** —— レビュアーはリンクを開き、リポジトリごとにまとめられた diff をファイル単位・フル文脈で読めます。
- **インラインコメント** —— Pull Request レビューのように、どの行にもコメントを残せます。
- **設計上サーバーレス** —— リンクが運ぶのはリポジトリ ID とコミット SHA だけ。diff はレビュアー自身のクローンから再構築されるため、コードがあなたたちのマシンを離れることはありません。

---

## 한국어

### AI가 생성한 코드를 직접 검토하세요

**Codex**, **Claude Code** 같은 AI 코딩 에이전트는 빠르지만, 빠른 것이 곧 정확한 것은 아닙니다. 뒤집힌 조건문이나 빠진 가드 절이 눈치채지 못한 사이 프로덕션까지 도달할 수 있습니다.

**CodeDelta는 모든 AI 변경에 전용 검토 공간을 제공합니다.** 작업 중인 파일에 변경을 덧칠하는 대신, 깨끗한 **읽기 전용 검토 패널**을 열어 각 변경을 맥락 속에서 읽고 블록 단위로 **Keep(유지)** 또는 **Undo(되돌리기)** 를 직접 선택하게 합니다. 코드는 AI가 작성하고, 무엇을 남길지는 당신이 결정합니다.

### 왜 전용 패널인가요?

대부분의 검토 도구는 에디터 *안에* 존재합니다. 데코레이션, 거터 마커, 고스트 텍스트가 바로 편집 중인 파일 위에 겹쳐집니다. 동작은 하지만 산만하고 방해가 됩니다. CodeDelta는 검토와 편집을 분리합니다. **실제 에디터는 그대로 두고**, 모든 변경은 전용 패널에서 검토합니다. 정말 편집하고 싶을 때는 클릭 한 번으로 실제 파일로 이동합니다.

### 주요 기능

- **읽기 전용 검토 패널** —— 검토는 작업 파일을 전혀 건드리지 않습니다. 편집하고 싶다면 **Edit** 클릭으로 실제 에디터가 열립니다.
- **파일 전체를 맥락과 함께** —— 익숙한 코드 diff 스타일(초록/빨강 줄, 사이드 바, +/− 마커)로 변경을 강조한 파일 전체를 표시. 흩어진 조각이 아닙니다.
- **변경 블록별 Keep 또는 Undo** —— 떠 있는 Keep/Undo 칩이 각 변경 바로 옆에. 블록 하나, 파일 전체, 혹은 전체를 한 번에 처리.
- **한 번에 한 파일** —— 변경 목록에서 파일을 클릭하면 첫 변경으로 바로 이동. 패널 툴바로 변경 사이를 이동.
- **모든 에이전트와 호환** —— 훅도 설정도 필요 없음. 디스크에 쓰기만 하면 CodeDelta가 감지합니다.
- **기본 활성화** —— 검토가 자동으로 시작되며, 상태 표시줄에서 언제든 전환 가능.

### 시작하기

1. CodeDelta 설치 —— 검토가 자동으로 시작됩니다.
2. AI 에이전트가 프로젝트를 편집하게 하세요.
3. 검토 패널을 열어 각 변경을 읽고 **Keep** 또는 **Undo** 를 클릭하세요.

### 덤: 가벼운 코드 리뷰

AI 변경 검토를 넘어, CodeDelta는 로컬 커밋을 공유 가능한 리뷰로 바꿔 줍니다 —— 서버도, 업로드도 필요 없습니다.

- **여러 커밋을 하나의 링크로** —— 여러 저장소에 걸친 커밋도 골라, 팀에게 보낼 단 하나의 리뷰 링크를 복사하세요.
- **읽기 전용, 한 줄씩** —— 리뷰어는 링크를 열어 저장소별로 묶인 diff를 파일 단위로, 전체 맥락과 함께 읽습니다.
- **인라인 코멘트** —— Pull Request 리뷰처럼 어떤 줄에도 코멘트를 남길 수 있습니다.
- **태생적으로 서버리스** —— 링크에는 저장소 ID와 커밋 SHA만 담깁니다. diff는 리뷰어 본인의 클론에서 재구성되므로, 코드는 결코 여러분의 머신을 벗어나지 않습니다.

---

## Español

### Mantén el control del código generado por IA

Los agentes de IA como **Codex** y **Claude Code** son rápidos, pero rápido no significa correcto. Una condición invertida o una cláusula de guarda eliminada puede colarse sin que lo notes y llegar a producción.

**CodeDelta le da a cada edición de la IA su propio espacio de revisión.** En lugar de pintar los cambios por todo el archivo en el que trabajas, abre un **panel de revisión de solo lectura** y limpio donde lees cada cambio en su contexto y decides conscientemente si **Keep (conservar)** o **Undo (deshacer)** — bloque por bloque. La IA escribe el código; tú decides qué se queda.

### ¿Por qué un panel dedicado?

La mayoría de las herramientas de revisión viven *dentro* de tu editor: decoraciones, marcadores en el margen y texto fantasma superpuestos al mismo archivo que editas. Funciona, pero es ruidoso y estorba. CodeDelta separa la revisión de la edición: **tu editor real queda intacto** y cada cambio se revisa en su propio panel. Cuando de verdad quieras editar, un clic te lleva al archivo real.

### Lo más destacado

- **Un panel de revisión de solo lectura** —— la revisión nunca toca tu archivo de trabajo. ¿Quieres editar? Un clic en **Edit** abre el editor real.
- **El archivo completo, en contexto** —— ve todo el archivo con los cambios resaltados en un estilo de diff familiar (líneas verdes/rojas, barras laterales, marcas +/−), no solo fragmentos sueltos.
- **Keep o Undo por bloque de cambio** —— chips flotantes de Keep/Undo justo al lado de cada cambio. Maneja un solo bloque, un archivo entero o todo a la vez.
- **Un archivo a la vez** —— haz clic en un archivo de la lista de cambios y aterriza en su primer cambio; navega entre cambios con la barra de herramientas del panel.
- **Funciona con cualquier agente** —— sin hooks ni configuración. Si una herramienta escribe en disco, CodeDelta lo detecta.
- **Activado por defecto** —— la revisión empieza automáticamente; actívala o desactívala desde la barra de estado.

### Empezar

1. Instala CodeDelta —— la revisión empieza automáticamente.
2. Deja que tu agente de IA edite el proyecto.
3. Abre el panel de revisión, lee cada cambio y haz clic en **Keep** o **Undo**.

### Además: revisión de código ligera

Más allá de revisar las ediciones de la IA, CodeDelta convierte tus commits locales en una revisión que puedes compartir —— sin servidor, sin subir nada.

- **Varios commits en un solo enlace** —— elige commits, incluso de varios repositorios, y copia un único enlace de revisión para tu equipo.
- **Solo lectura, línea por línea** —— quien revisa abre el enlace y lee el diff archivo por archivo, agrupado por repositorio y con todo el contexto.
- **Comentarios en línea** —— deja comentarios en cualquier línea, igual que en la revisión de un pull request.
- **Sin servidor por diseño** —— el enlace solo lleva IDs de repositorio y SHAs de commit; el diff se reconstruye desde el propio clon de quien revisa, así que tu código nunca sale de vuestras máquinas.

---

<div align="center">

MIT © CodeDelta

</div>

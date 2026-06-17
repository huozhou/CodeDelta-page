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

### Whether code is right still comes down to a human reading it

It doesn't matter if the code was **written by AI** or **by a teammate** — before it lands on the main branch and ships to production, only one thing truly has your back: **someone actually read it and caught the problems.**

CodeDelta nails that one thing across the two situations where it matters most — **reviewing AI edits**, and **reviewing your teammates' code**.

### Situation 1: AI is fast, but the diff it hands you is rough

**Codex and Claude Code rewrite half a file in seconds — but the way they show you the changes just isn't good enough.** Which lines changed, why, whether a key guard clause got quietly dropped or a condition flipped — it's often a blur. The thing that actually catches this is human review, yet you can't realistically read line by line once the agent has smeared edits across the whole project.

**CodeDelta gives every AI edit its own review bench.** Instead of painting changes onto the file you're editing, it opens a clean, **read-only Review panel** that shows each change in full context, so all you have to do is make one call: **Keep** or **Undo**.

- **A read-only panel that never touches your working file** — want to edit? One click on **Edit** drops you into the real editor.
- **The whole file, in context** — a familiar diff style (green/red lines, side bars, +/− markers), not scattered fragments.
- **Decide block by block** — a single block, a whole file, or everything at once; the Keep/Undo chips sit right next to each change.
- **Works with any agent, on by default** — no hooks, no setup. If a tool writes to disk, CodeDelta catches it.

### Situation 2: turn "watching a screen share" into "hunting for problems yourself"

**Team review often goes like this: hop on a video call, the author shares their screen and reads the code out loud, and you just passively follow along.** Want to stop and chew on one section, jump elsewhere to cross-check, or pin a question to a specific line? You can't — and that's exactly how bugs slip past everyone.

**CodeDelta puts review back on your own terms.** Pick the commits you want reviewed, generate **one share link**, and send it to a teammate. They open it right inside **VS Code** and review actively — grouped by repository, file by file, line by line — and **leave a comment on any line**, just like a pull request.

- **Pick commits, send a link** — choose any commits (across multiple repositories) and copy a single link.
- **Active, line-by-line, cross-referenceable** — no one else's cursor dragging you around; you set the pace.
- **Inline comments** — pin a question precisely to the line it's about.
- **Your code never leaves your machines** — it just has to be **Git-managed** with a local clone; the link carries only repository IDs and commit SHAs, and the diff is rebuilt locally — **no server, code stays put.**

### Get started

1. Install CodeDelta — review of AI edits starts automatically.
2. Let your AI agent edit the project, then **Keep** / **Undo** block by block in the Review panel.
3. Want to review with a teammate? Pick the commits, copy the share link, and send it — they open it in VS Code and comment line by line.

---

## 简体中文

### 代码到底对不对，最后还得人来看

无论代码是 **AI 写的**，还是**队友写的**，在它合进主干、发到线上之前，真正能兜底的只有一件事：**有人认真看过、挑得出问题**。

CodeDelta 就把这件事做透，覆盖两个最常见的场景——**审查 AI 的改动**，和**评审团队成员的代码**。

### 场景一：AI 写得飞快，但它给你的 diff 太糙了

**Codex、Claude Code 几秒钟就改完一片文件，可它们呈现改动的方式实在不行。** 改了哪些地方、为什么这么改、有没有顺手删掉一句关键判断、把某个条件写反——经常是一团模糊。能真正兜底的是人工 review，但你又不可能在 AI 把改动涂满整个工程时，硬着头皮逐行去翻。

**CodeDelta 给每一处 AI 改动一块专属的审查台。** 它不在你正在编辑的文件上乱涂，而是打开一个干净的**只读 Review 面板**，带完整上下文逐块呈现，你只需要做一个判断：**保留（Keep）**，还是**撤销（Undo）**。

- **只读面板，绝不碰你的工作文件** —— 想动手改？点一下 **Edit** 立刻跳进真正的编辑器。
- **整份文件、带上下文** —— 熟悉的 diff 风格高亮（绿/红整行、侧边色条、+/− 标记），不是零碎的片段。
- **逐块拍板** —— 单个改动块、整个文件、还是一次性全部，悬浮的 Keep/Undo 就在改动旁边。
- **兼容任何 Agent，默认开启** —— 无需 hook、无需配置，只要工具写入磁盘就能捕获。

### 场景二：把「开会看代码」变成「自己动手找问题」

**团队 review 常常是这样的：拉个视频会议，作者共享屏幕一行行念，你只能被动地跟着看。** 想停下来反复琢磨某一段、跳到别处对照、把疑问标在具体某一行——统统做不到，问题就这么从眼皮底下溜走了。

**CodeDelta 让 review 回到你自己的节奏。** 把需要 review 的提交挑出来，生成**一条分享链接**发给同事；对方在自己的 **VS Code** 里打开，按仓库分组、逐个文件、逐行地主动审阅，并能**在任意一行留下评论**，就像 Pull Request 一样。

- **挑提交、发链接** —— 选若干 commit（可跨多个仓库），复制一条链接即可。
- **主动、逐行、可对照** —— 不再被别人的光标牵着走，节奏由你掌控。
- **行内评论** —— 把疑问精确地钉在某一行。
- **代码不出本地** —— 前提是代码用 **Git 管理**、本地有这份克隆；链接里只带仓库 ID 和 commit SHA，diff 由对方本地重建，**无需服务器，代码永远不离开你们的机器**。

### 快速上手

1. 安装 CodeDelta，AI 改动的审查自动开启。
2. 让 AI 助手修改项目，在 Review 面板里逐块 **Keep** / **Undo**。
3. 想和同事 review？挑出提交、复制分享链接发出去；对方在 VS Code 里打开、逐行评论。

---

## 日本語

### コードが正しいかどうかは、結局「人が読む」ことで決まる

そのコードが **AI が書いた**ものでも、**チームメイトが書いた**ものでも関係ありません。main ブランチに入り、本番へ出ていく前に、本当に頼れるのはただ一つ —— **誰かがちゃんと読み、問題を見つけた**という事実です。

CodeDelta は、それが最も重要になる 2 つの場面でこの一点を磨き込みます —— **AI の編集をレビューする**ことと、**チームメイトのコードをレビューする**ことです。

### 場面 1：AI は速い。でも見せてくる diff が雑すぎる

**Codex も Claude Code も数秒でファイルを書き換えますが、その変更の見せ方がまるで足りていません。** どの行が、なぜ変わったのか、重要なガード節がこっそり消えていないか、条件が反転していないか —— たいていぼんやりしたままです。これを本当に食い止めるのは人のレビューですが、AI がプロジェクト全体に変更を塗り広げた後では、現実的に一行ずつ読むのは不可能です。

**CodeDelta は、すべての AI 編集に専用のレビュー台を用意します。** 編集中のファイルに塗り重ねるのではなく、クリーンな**読み取り専用のレビューパネル**を開いて各変更を完全な文脈で示すので、あなたがするのはたった一つの判断 —— **Keep** か **Undo** だけです。

- **作業ファイルに一切触れない読み取り専用パネル** —— 編集したい？ **Edit** をワンクリックで本物のエディターへ。
- **ファイル全体を文脈つきで** —— 慣れ親しんだ diff スタイル（緑/赤の行、サイドバー、+/− マーカー）。断片ではありません。
- **ブロック単位で判断** —— 1 ブロック、ファイル全体、または一括で。Keep/Undo は各変更のすぐ隣に。
- **あらゆるエージェントに対応・デフォルトで有効** —— フックも設定も不要。ディスクに書き込めば検知します。

### 場面 2：「画面共有を眺める」を「自分で問題を探す」に変える

**チームのレビューはよくこうなります：ビデオ会議に入り、作者が画面を共有してコードを読み上げ、あなたはただ受け身でついていくだけ。** 一か所を立ち止まってじっくり考えたい、別の場所へ飛んで照らし合わせたい、ある行に疑問をピン留めしたい —— どれもできず、バグはそうやって全員の目をすり抜けます。

**CodeDelta はレビューをあなた自身のペースに取り戻します。** レビューしたいコミットを選んで**1 本の共有リンク**を生成し、チームメイトに送るだけ。相手は **VS Code** の中で開き、リポジトリごと・ファイルごと・行ごとに能動的にレビューし、**どの行にもコメント**を残せます。Pull Request と同じ感覚です。

- **コミットを選んでリンクを送る** —— 複数リポジトリにまたがるコミットも選び、1 本のリンクをコピーするだけ。
- **能動的・行単位・照合できる** —— 他人のカーソルに引きずられず、ペースはあなたが握ります。
- **インラインコメント** —— 疑問をその行に正確にピン留め。
- **コードはマシンから出ない** —— 必要なのはコードが **Git 管理**され、ローカルにクローンがあることだけ。リンクが運ぶのはリポジトリ ID とコミット SHA のみで、diff はローカルで再構築されます —— **サーバー不要、コードはそのまま。**

### 使い方

1. CodeDelta をインストール —— AI 編集のレビューは自動で始まります。
2. AI エージェントにプロジェクトを編集させ、レビューパネルでブロックごとに **Keep** / **Undo**。
3. チームでレビューしたい？ コミットを選び、共有リンクをコピーして送るだけ —— 相手は VS Code で開いて行ごとにコメントします。

---

## 한국어

### 코드가 맞는지는 결국 사람이 읽어야 판가름 납니다

코드를 **AI가 작성**했든 **팀원이 작성**했든 상관없습니다. main 브랜치에 들어가 프로덕션으로 나가기 전, 진짜로 당신을 지켜 주는 건 단 하나 —— **누군가 제대로 읽고 문제를 잡아냈다**는 사실입니다.

CodeDelta는 그 한 가지가 가장 중요한 두 상황에서 이를 확실히 해냅니다 —— **AI 편집 검토**, 그리고 **팀원 코드 리뷰**입니다.

### 상황 1: AI는 빠르지만, 보여 주는 diff는 너무 거칩니다

**Codex와 Claude Code는 몇 초 만에 파일 절반을 다시 쓰지만, 변경을 보여 주는 방식이 영 부족합니다.** 어떤 줄이 왜 바뀌었는지, 핵심 가드 절이 슬그머니 사라졌는지, 조건이 뒤집혔는지 —— 대개 흐릿합니다. 이를 진짜로 잡아내는 건 사람의 리뷰지만, AI가 프로젝트 전체에 변경을 발라 놓은 뒤 한 줄씩 읽기란 현실적으로 불가능합니다.

**CodeDelta는 모든 AI 편집에 전용 검토대를 마련합니다.** 작업 중인 파일에 덧칠하는 대신, 깨끗한 **읽기 전용 검토 패널**을 열어 각 변경을 완전한 맥락으로 보여 주므로, 당신은 단 하나만 결정하면 됩니다 —— **Keep** 또는 **Undo**.

- **작업 파일을 전혀 건드리지 않는 읽기 전용 패널** —— 편집하고 싶다면 **Edit** 클릭 한 번으로 실제 에디터로.
- **파일 전체를 맥락과 함께** —— 익숙한 diff 스타일(초록/빨강 줄, 사이드 바, +/− 마커). 흩어진 조각이 아닙니다.
- **블록 단위로 결정** —— 블록 하나, 파일 전체, 또는 한 번에 전부. Keep/Undo는 각 변경 바로 옆에.
- **모든 에이전트와 호환, 기본 활성화** —— 훅도 설정도 불필요. 디스크에 쓰면 감지합니다.

### 상황 2: '화면 공유 지켜보기'를 '직접 문제 찾기'로

**팀 리뷰는 흔히 이렇습니다: 화상 회의에 들어가면 작성자가 화면을 공유하며 코드를 읽어 주고, 당신은 그저 수동적으로 따라갑니다.** 한 부분에서 멈춰 곱씹고, 다른 곳으로 건너뛰어 대조하고, 특정 줄에 의문을 핀으로 꽂고 싶어도 —— 모두 불가능하고, 버그는 그렇게 모두의 눈을 빠져나갑니다.

**CodeDelta는 리뷰를 당신의 페이스로 되돌립니다.** 리뷰할 커밋을 골라 **하나의 공유 링크**를 만들어 팀원에게 보내세요. 상대는 자신의 **VS Code** 안에서 열어 저장소별·파일별·줄별로 능동적으로 검토하고, **어떤 줄에든 코멘트**를 남깁니다. Pull Request와 똑같습니다.

- **커밋 고르고 링크 전송** —— 여러 저장소에 걸친 커밋도 골라 링크 하나만 복사.
- **능동적·줄 단위·대조 가능** —— 남의 커서에 끌려다니지 않고, 페이스는 당신이 잡습니다.
- **인라인 코멘트** —— 의문을 바로 그 줄에 정확히 핀으로.
- **코드는 머신을 벗어나지 않습니다** —— 코드가 **Git으로 관리**되고 로컬에 클론만 있으면 됩니다. 링크에는 저장소 ID와 커밋 SHA만 담기고 diff는 로컬에서 재구성됩니다 —— **서버 불필요, 코드는 그대로.**

### 시작하기

1. CodeDelta 설치 —— AI 편집 검토가 자동으로 시작됩니다.
2. AI 에이전트가 프로젝트를 편집하게 하고, 검토 패널에서 블록별로 **Keep** / **Undo**.
3. 팀원과 리뷰하고 싶다면? 커밋을 고르고 공유 링크를 복사해 보내세요 —— 상대는 VS Code에서 열어 줄별로 코멘트합니다.

---

## Español

### Que el código sea correcto, al final, depende de que alguien lo lea

No importa si lo escribió **la IA** o **un compañero**: antes de que llegue a la rama principal y salga a producción, solo una cosa te respalda de verdad —— **que alguien lo haya leído y haya encontrado los problemas.**

CodeDelta clava justo eso en las dos situaciones donde más importa —— **revisar las ediciones de la IA** y **revisar el código de tu equipo**.

### Situación 1: la IA es rápida, pero el diff que te entrega es tosco

**Codex y Claude Code reescriben medio archivo en segundos, pero la forma en que te muestran los cambios no da la talla.** Qué líneas cambiaron, por qué, si se cayó sin querer una cláusula de guarda o se invirtió una condición —— suele ser un borrón. Lo que de verdad atrapa esto es la revisión humana, pero no puedes leer línea por línea cuando el agente ya untó cambios por todo el proyecto.

**CodeDelta le da a cada edición de la IA su propia mesa de revisión.** En lugar de pintar sobre el archivo que editas, abre un **panel de revisión de solo lectura** y limpio que muestra cada cambio en contexto completo, así solo tienes que tomar una decisión: **Keep** o **Undo**.

- **Un panel de solo lectura que nunca toca tu archivo de trabajo** —— ¿quieres editar? Un clic en **Edit** te lleva al editor real.
- **El archivo completo, en contexto** —— un estilo de diff familiar (líneas verdes/rojas, barras laterales, marcas +/−), no fragmentos sueltos.
- **Decide bloque por bloque** —— un bloque, un archivo entero o todo a la vez; los chips Keep/Undo están justo al lado de cada cambio.
- **Funciona con cualquier agente, activado por defecto** —— sin hooks ni configuración. Si una herramienta escribe en disco, lo detecta.

### Situación 2: convierte "mirar una pantalla compartida" en "buscar problemas tú mismo"

**La revisión en equipo suele ser así: entras a una videollamada, el autor comparte pantalla y lee el código en voz alta, y tú solo sigues pasivamente.** ¿Quieres detenerte a rumiar una sección, saltar a otro sitio para contrastar o fijar una duda en una línea concreta? No puedes —— y así es exacto como los errores se les escapan a todos.

**CodeDelta devuelve la revisión a tu propio ritmo.** Elige los commits que quieres revisar, genera **un enlace para compartir** y envíaselo a un compañero. Lo abre dentro de **VS Code** y revisa de forma activa —— agrupado por repositorio, archivo por archivo, línea por línea —— y **deja un comentario en cualquier línea**, igual que en un pull request.

- **Elige commits, envía un enlace** —— escoge commits (incluso de varios repositorios) y copia un único enlace.
- **Activo, línea por línea, contrastable** —— sin el cursor de otra persona arrastrándote; tú marcas el ritmo.
- **Comentarios en línea** —— fija la duda exactamente en la línea que le corresponde.
- **Tu código nunca sale de vuestras máquinas** —— solo tiene que estar **gestionado con Git** y con un clon local; el enlace lleva solo IDs de repositorio y SHAs de commit, y el diff se reconstruye en local —— **sin servidor, el código se queda donde está.**

### Empezar

1. Instala CodeDelta —— la revisión de las ediciones de la IA empieza automáticamente.
2. Deja que tu agente de IA edite el proyecto y haz **Keep** / **Undo** bloque por bloque en el panel de revisión.
3. ¿Quieres revisar con un compañero? Elige los commits, copia el enlace para compartir y envíalo —— lo abre en VS Code y comenta línea por línea.

---

<div align="center">

MIT © CodeDelta

</div>

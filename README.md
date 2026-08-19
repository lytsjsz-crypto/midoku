[index.html](https://github.com/user-attachments/files/31210012/index.html)
<!doctype html>
<html lang="ja">
<head>
<meta charset="utf-8">
<meta name="viewport" content="width=device-width,initial-scale=1">
<title>未読 MIDOKU｜ウェブ試作版</title>
<style>
:root{
  --bg:#f3f1ec; --paper:#fffdf8; --ink:#171717; --muted:#76736c;
  --line:#d8d4ca; --soft:#ebe7de; --black:#111; --radius:18px;
  --support:#f4bf52; --understand:#74a9c7; --question:#dc716c;
  --disabled:#a7a39a;
}
*{box-sizing:border-box}
html{scroll-behavior:smooth}
body{margin:0;background:var(--bg);color:var(--ink);font-family:"Hiragino Kaku Gothic ProN","Yu Gothic","Noto Sans JP",system-ui,sans-serif;line-height:1.75}
button{font:inherit}
button:focus-visible{outline:3px solid rgba(0,0,0,.25);outline-offset:2px}
.wrap{max-width:1460px;margin:auto;padding:22px}
.topbar{height:64px;display:flex;align-items:center;justify-content:space-between;border-bottom:1px solid var(--line);margin-bottom:22px}
.brand{font-family:Georgia,"Yu Mincho",serif;font-size:23px;letter-spacing:.1em}
.brand small{font-family:inherit;font-size:11px;letter-spacing:.16em;color:var(--muted);margin-left:12px}
.topmeta{font-size:12px;letter-spacing:.08em;color:var(--muted)}
.screen{display:none}.screen.active{display:block}
.start{max-width:1100px;margin:32px auto}
.intro{display:grid;grid-template-columns:1.05fr .95fr;gap:18px}
.hero,.panel{background:var(--paper);border:1px solid var(--line);border-radius:var(--radius)}
.hero{padding:42px}
.eyebrow{font-size:11px;letter-spacing:.2em;text-transform:uppercase;color:var(--muted)}
.hero h1{font-family:Georgia,"Yu Mincho",serif;font-size:64px;line-height:1;margin:18px 0 14px;letter-spacing:.08em}
.hero p{margin:0;color:#4d4b46;max-width:48em}
.source-note{margin-top:24px;padding-top:18px;border-top:1px solid var(--line);font-size:12px;color:var(--muted)}
.role-panel{padding:28px}
.role-panel h2{font-size:20px;margin:3px 0 18px}
.roles{display:grid;grid-template-columns:1fr 1fr;gap:10px}
.role-card{border:1px solid var(--line);background:#fff;border-radius:14px;padding:16px;text-align:left;cursor:pointer;min-height:155px;transition:.16s}
.role-card:hover{transform:translateY(-2px);border-color:#999}
.role-card.selected{border:2px solid #111;padding:15px;box-shadow:0 6px 22px rgba(0,0,0,.07)}
.role-num{font-size:10px;color:var(--muted);letter-spacing:.16em}
.role-card h3{margin:5px 0;font-size:17px}
.role-quote{font-family:"Yu Mincho",serif;font-size:12px;color:#555;margin:0}
.role-detail{display:none;margin-top:15px;padding:15px;background:#f5f2eb;border-radius:12px;font-size:12px;color:#47443f}
.role-card.selected .role-detail{display:block}
.role-detail b{display:block;margin:8px 0 3px}
.primary{width:100%;margin-top:14px;border:0;border-radius:999px;background:#111;color:white;padding:14px 18px;cursor:pointer;font-weight:700;letter-spacing:.04em}
.primary:disabled{opacity:.28;cursor:not-allowed}
.game-grid{display:grid;grid-template-columns:190px minmax(0,1fr) 310px;gap:16px;align-items:start}
.sidebar,.maincol{min-width:0}
.sidebar .panel{padding:16px;margin-bottom:12px}
.sticky{position:sticky;top:14px}
.side-title{font-size:10px;letter-spacing:.16em;color:var(--muted);margin-bottom:9px}
.month-grid{display:grid;grid-template-columns:repeat(3,1fr);gap:5px}
.month-cell{height:34px;border:1px solid var(--line);border-radius:8px;display:grid;place-items:center;font-size:11px;color:#999}
.month-cell.done{background:#171717;color:#fff;border-color:#171717}
.month-cell.current{border:2px solid #171717;color:#171717;font-weight:800}
.stat{display:flex;justify-content:space-between;gap:12px;padding:7px 0;border-top:1px solid var(--soft);font-size:12px}
.stat:first-of-type{border-top:0}
.stat b{text-align:right}
.event-card{padding:32px 34px}
.event-head{display:flex;align-items:flex-start;justify-content:space-between;gap:18px;border-bottom:1px solid var(--line);padding-bottom:18px}
.month-tag{font-size:12px;letter-spacing:.12em;color:var(--muted)}
.event-card h1{font-family:"Yu Mincho",serif;font-size:34px;margin:3px 0 0}
.role-badge{border:1px solid var(--line);border-radius:999px;padding:7px 11px;font-size:11px;white-space:nowrap}
.scenario{white-space:pre-line;font-family:"Yu Mincho",serif;font-size:16px;margin:24px 0 26px}
.phase{margin-top:16px;padding:26px 30px}
.phase.hidden{display:none}
.phase-kicker{font-size:10px;letter-spacing:.16em;color:var(--muted)}
.phase h2{margin:4px 0 7px;font-size:20px}
.phase-desc{font-size:12px;color:var(--muted);margin:0 0 14px}
.choices{display:grid;gap:9px}
.choice{display:grid;grid-template-columns:48px 1fr;gap:12px;align-items:start;width:100%;border:1px solid var(--line);background:#fff;border-radius:13px;padding:15px;text-align:left;cursor:pointer;transition:.14s}
.choice:hover:not(:disabled){border-color:#555;transform:translateY(-1px)}
.choice.selected{border:2px solid #111;padding:14px;background:#faf8f2}
.choice:disabled{cursor:not-allowed;background:#eeece7;color:#8b877e}
.letter{width:36px;height:36px;border-radius:50%;background:#171717;color:#fff;display:grid;place-items:center;font-family:Georgia,serif;font-size:18px}
.choice:disabled .letter{background:#9e9a92}
.choice-text{white-space:pre-line;font-size:14px}
.restriction{display:block;margin-top:8px;padding:8px 10px;border-left:3px solid #8f8a80;background:#e5e1d8;font-size:11px;white-space:pre-line;color:#666}
.peer-list{display:grid;gap:12px}
.peer{border:1px solid var(--line);border-radius:14px;padding:16px;background:#fff}
.peer-top{display:flex;justify-content:space-between;align-items:center;gap:10px}
.peer-name{font-size:11px;color:var(--muted)}
.peer-choice{width:34px;height:34px;display:grid;place-items:center;border-radius:50%;background:#171717;color:#fff;font-family:Georgia,serif}
.peer-text{white-space:pre-line;font-size:13px;margin:12px 0}
.eval-buttons{display:grid;grid-template-columns:repeat(3,1fr);gap:7px}
.eval-btn{border:1px solid var(--line);border-radius:10px;background:#faf9f5;padding:9px 6px;cursor:pointer;font-weight:700;font-size:12px;position:relative}
.eval-btn[data-value="支持"]{border-bottom:4px solid var(--support)}
.eval-btn[data-value="理解"]{border-bottom:4px solid var(--understand)}
.eval-btn[data-value="疑問"]{border-bottom:4px solid var(--question)}
.eval-btn.selected{background:#151515;color:#fff;border-color:#151515}
.eval-btn:disabled{opacity:.3;cursor:not-allowed}
.hand-panel{padding:17px!important}
.hand-title-line{display:flex;align-items:end;justify-content:space-between;margin-bottom:11px}
.hand-total{font-size:11px;color:var(--muted)}
.hand-total b{font-size:20px;color:#111;margin-right:3px}
.hand-grid{display:grid;grid-template-columns:repeat(3,1fr);gap:7px}
.hand-card{background:#fff;border:1px solid var(--line);border-radius:12px;padding:10px 7px;text-align:center;position:relative;overflow:hidden}
.hand-card::before{content:"";position:absolute;left:0;right:0;top:0;height:4px}
.hand-card.support::before{background:var(--support)}
.hand-card.understand::before{background:var(--understand)}
.hand-card.question::before{background:var(--question)}
.hand-name{font-size:11px;margin-top:2px}
.hand-num{font-family:Georgia,serif;font-size:28px;line-height:1.15}
.hand-plan{font-size:9px;color:var(--muted);min-height:16px}
.hand-note{font-size:10px;color:var(--muted);margin:10px 0 0;padding-top:9px;border-top:1px solid var(--soft)}
.move-flash{margin-top:9px;background:#f0ede5;border-radius:10px;padding:9px 10px;font-size:10px;display:none;white-space:pre-line}
.move-flash.show{display:block}
.env-card{background:#111!important;color:#fff;border-color:#111!important}
.env-card .side-title{color:#aaa}
.env-name{font-family:"Yu Mincho",serif;font-size:18px;margin-bottom:7px}
.env-desc{font-size:10px;color:#d4d1cb;white-space:pre-line;max-height:130px;overflow:auto}
.env-effect{font-size:10px;margin-top:10px;padding-top:9px;border-top:1px solid #444;white-space:pre-line}
.room-row{font-size:11px;padding:6px 0;border-top:1px solid var(--soft);display:flex;justify-content:space-between}
.room-row:first-of-type{border-top:0}
.log{max-height:200px;overflow:auto}
.log-item{font-size:10px;padding:7px 0;border-top:1px solid var(--soft);color:#6d6961}
.log-item b{color:#222}
.received{display:grid;grid-template-columns:repeat(3,1fr);gap:8px;margin:14px 0}
.vote{border:1px solid var(--line);border-radius:12px;padding:12px;text-align:center;background:#fff}
.vote strong{display:block;font-size:16px;margin-top:4px}
.vote.support{border-top:5px solid var(--support)}
.vote.understand{border-top:5px solid var(--understand)}
.vote.question{border-top:5px solid var(--question)}
.vote.ignored{opacity:.4;text-decoration:line-through}
.vote small{font-size:9px;color:var(--muted)}
.rulebox{border-radius:12px;background:#f1eee6;padding:14px;font-size:12px;white-space:pre-line}
.effective{display:flex;gap:7px;flex-wrap:wrap;margin-top:8px}
.pill{padding:4px 8px;border-radius:999px;background:#fff;border:1px solid var(--line);font-size:10px}
.overlay{position:fixed;inset:0;background:rgba(15,15,15,.68);display:none;align-items:center;justify-content:center;padding:20px;z-index:50}
.overlay.show{display:flex}
.modal{width:min(720px,100%);max-height:90vh;overflow:auto;background:var(--paper);border-radius:20px;padding:30px}
.modal h2{font-family:"Yu Mincho",serif;margin:4px 0 12px}
.quarter-counts{display:grid;grid-template-columns:repeat(3,1fr);gap:8px;margin:16px 0}
.qc{border:1px solid var(--line);border-radius:12px;text-align:center;padding:10px}
.qc b{display:block;font-size:26px;font-family:Georgia,serif}
.next-env{background:#111;color:#fff;padding:18px;border-radius:14px;margin:14px 0}
.next-env h3{margin:0 0 7px;font-family:"Yu Mincho",serif}
.next-env p{font-size:11px;white-space:pre-line;margin:0;color:#ddd}
.ending-grid{display:grid;grid-template-columns:1fr 1fr;gap:16px}
.ending-card{background:#111;color:#fff;border-radius:20px;padding:38px;min-height:570px;display:flex;flex-direction:column}
.ending-code{font-size:12px;letter-spacing:.18em;color:#aaa}
.ending-card h1{font-family:"Yu Mincho",serif;font-size:30px;margin:10px 0 2px}
.ending-type{font-size:12px;color:#aaa}
.ending-front{white-space:pre-line;font-family:"Yu Mincho",serif;font-size:15px;margin-top:35px}
.ending-letter{font-family:Georgia,serif;font-size:110px;opacity:.08;margin-top:auto;text-align:right;line-height:1}
.ending-right{padding:30px}
.ending-back{white-space:pre-line;font-family:"Yu Mincho",serif;border-bottom:1px solid var(--line);padding-bottom:22px}
.summary-title{font-size:18px;margin:22px 0 8px}
.timeline{display:grid;grid-template-columns:repeat(4,1fr);gap:6px}
.t{border:1px solid var(--line);border-radius:9px;padding:7px;font-size:9px}
.t b{display:block;font-size:13px}
.restart{margin-top:20px}
.toast{position:fixed;bottom:22px;left:50%;transform:translate(-50%,20px);opacity:0;pointer-events:none;background:#111;color:#fff;border-radius:999px;padding:9px 15px;font-size:11px;transition:.2s;z-index:70}
.toast.show{opacity:1;transform:translate(-50%,0)}
@media(max-width:1040px){
  .game-grid{grid-template-columns:160px minmax(0,1fr)}
  .rightbar{grid-column:1/-1;display:grid;grid-template-columns:1.1fr 1fr 1fr;gap:12px}
  .rightbar .panel{margin:0}
  .rightbar.sticky{position:static}
}
@media(max-width:760px){
  .wrap{padding:10px}
  .topbar{height:52px}.brand{font-size:18px}.brand small,.topmeta{display:none}
  .intro{grid-template-columns:1fr}.hero{padding:26px}.hero h1{font-size:46px}
  .roles{grid-template-columns:1fr}
  .game-grid{grid-template-columns:1fr}
  .leftbar{display:none}
  .maincol{order:1}.rightbar{order:0;grid-template-columns:1fr;display:block}
  .rightbar .panel{margin-bottom:9px}
  .event-card{padding:24px 20px}.event-card h1{font-size:28px}
  .phase{padding:20px 18px}
  .event-head{display:block}.role-badge{display:inline-block;margin-top:10px}
  .received{grid-template-columns:1fr}
  .ending-grid{grid-template-columns:1fr}.ending-card{min-height:480px}
  .timeline{grid-template-columns:repeat(3,1fr)}
}
</style>
</head>
<body>
<div class="wrap">
<header class="topbar">
  <div class="brand">未読 <span>MIDOKU</span><small>ウェブ試作版</small></div>
  <div class="topmeta">12か月・4人モード</div>
</header>

<section id="startScreen" class="screen active">
<div class="start">
  <div class="intro">
    <div class="hero">
      <div class="eyebrow">物語型選択ゲーム</div>
      <h1>未読</h1>
      <p>12か月を通して、自分の選択、他者からの評価、社会環境の変化を体験します。評価カードは使うたびに相手へ移動し、次の月の自分の手札そのものが変わっていきます。</p>
      <div class="source-note">この試作版では、イベント・キャラクター・社会環境・エンディングの本文に、制作資料の日本語原文を使用しています。</div>
    </div>
    <div class="panel role-panel">
      <div class="eyebrow">ゲーム開始</div>
      <h2>キャラクターを選ぶ</h2>
      <div class="roles" id="roles"></div>
      <button id="startBtn" class="primary" disabled>このキャラクターで始める</button>
    </div>
  </div>
</div>
</section>

<section id="gameScreen" class="screen">
<div class="game-grid">
  <aside class="sidebar leftbar sticky">
    <div class="panel">
      <div class="side-title">12か月</div>
      <div class="month-grid" id="monthGrid"></div>
    </div>
    <div class="panel">
      <div class="side-title">記録</div>
      <div class="stat"><span>能動的変更</span><b id="activeStat">0</b></div>
      <div class="stat"><span>受動的変更</span><b id="passiveStat">0</b></div>
      <div class="stat"><span>変更なし</span><b id="sameStat">0</b></div>
    </div>
  </aside>

  <main class="maincol">
    <article class="panel event-card">
      <div class="event-head">
        <div>
          <div class="month-tag" id="monthTag"></div>
          <h1 id="eventTitle"></h1>
        </div>
        <div class="role-badge" id="roleBadge"></div>
      </div>
      <div class="scenario" id="scenario"></div>
    </article>

    <section class="panel phase" id="initialPhase">
      <div class="phase-kicker">最初の選択</div>
      <h2>あなたなら、どうしますか。</h2>
      <p class="phase-desc">キャラクターによって選べない選択肢があります。</p>
      <div class="choices" id="initialChoices"></div>
    </section>

    <section class="panel phase hidden" id="peerPhase">
      <div class="phase-kicker">他者への評価</div>
      <h2>他の3人の選択を評価する</h2>
      <p class="phase-desc">相手の人格ではなく、この月の「選択」に対して、手札から1枚ずつ出します。手元にないカードは選べません。</p>
      <div class="peer-list" id="peerList"></div>
      <button class="primary" id="sendEvalBtn" disabled>3人への評価を送る</button>
    </section>

    <section class="panel phase hidden" id="feedbackPhase">
      <div class="phase-kicker">あなたに届いた評価</div>
      <h2>3人から評価カードが届きました</h2>
      <div class="received" id="received"></div>
      <div class="rulebox" id="ruleBox"></div>
      <h2 style="margin-top:24px">最終選択</h2>
      <p class="phase-desc">社会環境と評価の組み合わせを適用したあと、キャラクター制限をもう一度適用します。</p>
      <div class="choices" id="finalChoices"></div>
      <button class="primary" id="confirmFinal" disabled>最終選択を確定する</button>
    </section>
  </main>

  <aside class="sidebar rightbar sticky">
    <div class="panel hand-panel">
      <div class="hand-title-line">
        <div><div class="side-title">あなたの手札</div><b>評価カード</b></div>
        <div class="hand-total">合計 <b id="handTotal">6</b>枚</div>
      </div>
      <div class="hand-grid">
        <div class="hand-card support"><div class="hand-name">支持</div><div class="hand-num" id="handSupport">2</div><div class="hand-plan" id="planSupport"></div></div>
        <div class="hand-card understand"><div class="hand-name">理解</div><div class="hand-num" id="handUnderstand">2</div><div class="hand-plan" id="planUnderstand"></div></div>
        <div class="hand-card question"><div class="hand-name">疑問</div><div class="hand-num" id="handQuestion">2</div><div class="hand-plan" id="planQuestion"></div></div>
      </div>
      <p class="hand-note">使用した評価カードは相手へ移動します。月末に初期構成へ戻りません。</p>
      <div class="move-flash" id="moveFlash"></div>
    </div>

    <div class="panel env-card">
      <div class="side-title">現在の社会環境</div>
      <div class="env-name" id="envName">世論空間</div>
      <div class="env-desc" id="envDesc"></div>
      <div class="env-effect" id="envEffect"></div>
    </div>

    <div class="panel">
      <div class="side-title">4人ルーム（試作）</div>
      <div id="room"></div>
      <div class="side-title" style="margin-top:13px">進行記録</div>
      <div class="log" id="log"></div>
    </div>
  </aside>
</div>
</section>

<section id="endingScreen" class="screen">
<div class="ending-grid">
  <div class="ending-card">
    <div class="ending-code" id="endingCode"></div>
    <h1 id="endingTitle"></h1>
    <div class="ending-type" id="endingType"></div>
    <div class="ending-front" id="endingFront"></div>
    <div class="ending-letter" id="endingLetter"></div>
  </div>
  <div class="panel ending-right">
    <div class="ending-back" id="endingBack"></div>
    <h2 class="summary-title">あなたの12か月</h2>
    <div class="stat"><span>最終選択 A / B / C</span><b id="endingABC"></b></div>
    <div class="stat"><span>能動的変更</span><b id="endingActive"></b></div>
    <div class="stat"><span>受動的変更</span><b id="endingPassive"></b></div>
    <div class="timeline" id="timeline"></div>
    <div id="tieNote" class="source-note" style="display:none"></div>
    <button class="primary restart" id="restartBtn">もう一度始める</button>
  </div>
</div>
</section>
</div>

<div class="overlay" id="quarterOverlay">
  <div class="modal">
    <div class="eyebrow">3か月ごとの集計</div>
    <h2 id="quarterTitle"></h2>
    <p class="phase-desc">4人全員の直近3か月の最終選択を集計し、次の3か月の社会環境を決定します。</p>
    <div class="quarter-counts">
      <div class="qc">A<b id="qA">0</b></div>
      <div class="qc">B<b id="qB">0</b></div>
      <div class="qc">C<b id="qC">0</b></div>
    </div>
    <div class="next-env">
      <div class="side-title">次の社会環境</div>
      <h3 id="qEnv"></h3>
      <p id="qEnvDesc"></p>
      <p id="qEnvEffect" style="margin-top:10px;padding-top:10px;border-top:1px solid #444"></p>
    </div>
    <button class="primary" id="quarterContinue">次の月へ進む</button>
  </div>
</div>

<div class="toast" id="toast"></div>

<script>
const EVENTS = [{"m": 1, "title": "自己統制", "scenario": "時間を確認するだけのつもりだった。\nしかし気づけばショート動画を開き、次から次へと見続けてしまう。\n窓の外はすでに明るくなっていた。\nあと三時間で仕事や授業に向かわなければならない。\nもう休まなければならないと分かっている。\nそれでも、頭はまだ興奮したままで、スマートフォンを置くことができない。", "options": {"A": "眠れないのなら、そのまま朝までスマートフォンを見続ける。", "B": "スマートフォンを置き、アラームをセットして、眠れるだけ眠る。", "C": "翌日の仕事や授業を休み、予定をいったん見直して、まずは睡眠を優先する。"}, "restrictions": []}, {"m": 2, "title": "社会的比較", "scenario": "友人が何気なく投稿した内容が突然話題になり、一気に人気を集めた。\nコメント欄には称賛の言葉があふれ、多くの人がその投稿を共有している。\n自分も同じように努力してきたはずなのに、返ってきた反応はまったく違っていた。\n悔しさや焦りが、少しずつ胸の中に広がっていく。", "options": {"A": "すぐに自分の投稿を見直し、相手よりも良い作品を目指して作り直す。", "B": "相手のページを閉じ、それ以上は見ないようにして、自分のペースで制作を続ける。", "C": "「やっぱり自分には才能がないのかもしれない。」\nそんな思いが頭をよぎり、創作を続ける気力を失ってしまう。"}, "restrictions": [{"role": "03", "option": "C", "reason": "ここで諦めたら、本当に何も残らない。\n次の挑戦こそ、未来を変えるきっかけになるかもしれない。\nだから、まだ立ち止まるわけにはいかない。"}]}, {"m": 3, "title": "社会的承認", "scenario": "あなたの投稿が人気クリエイターにシェアされ、一気に多くの人の目に触れることになった。\n応援のコメントが届く一方で、批判や疑問の声も少しずつ増えていく。\n通知は鳴り止まず、フォロワーも増え、思いがけず仕事の依頼まで届き始めた。\n突然、多くの人に「見られる存在」になったことを実感する。", "options": {"A": "注目されている今の流れを逃さないよう、内容を少し工夫しながら関連する投稿を続ける。", "B": "大切なコメントや仕事の連絡だけに返信し、これまでどおりのペースで投稿を続ける。", "C": "これ以上注目されることに不安を感じ、しばらく投稿を休むことにする。"}, "restrictions": [{"role": "03", "option": "C", "reason": "ようやく巡ってきたチャンスを、不安だけで手放すわけにはいかない。\n今ここで立ち止まれば、積み重ねてきたものまで失ってしまうかもしれない。"}]}, {"m": 4, "title": "自己疑念", "scenario": "長い時間をかけて、自分でも納得できる作品が完成した。\n投稿する前までは、「最近で一番いい作品ができた」と思っていた。\nしかし、数時間が経っても、閲覧数は伸びず、「いいね」もほとんど増えない。ss", "options": {"A": "タイトルや内容を見直し、今の流行に合わせた表現へと変更する。", "B": "作品はそのまま残し、しばらく様子を見てから調整するかどうかを決める。", "C": "今回の投稿を削除する。\n時間をかけて作った作品が、誰にも見てもらえないまま残ることに耐えられない。"}, "restrictions": []}, {"m": 5, "title": "アイデンティティ", "scenario": "日常を記録した投稿をSNSに公開した。\n翌日、学校の先生（あるいは職場の上司）から、突然こう声をかけられる。\n「昨日の投稿、君だったよね？」\nその瞬間、あなたは気づく。\nSNSは画面の向こうだけの世界ではなく、現実ともつながっているのだと。", "options": {"A": "その投稿が自分のものだと素直に認める。\nこれからも、周囲の視線を気にしすぎず、自分らしい発信を続ける。", "B": "これからは公開範囲を設定し、見せたい相手にだけ投稿を公開する。", "C": "過去の投稿を一部削除し、私生活を公開する機会を減らす。\nSNSと現実との距離を、自分なりに引き直すことにする。"}, "restrictions": []}, {"m": 6, "title": "誤解の拡散", "scenario": "コメント欄に、軽い冗談のつもりで一言を書き込んだ。\nしかし、しばらくすると、その言葉だけが切り取られ、スクリーンショットとして拡散されていた。\n前後の文脈は無視され、攻撃的な言葉まで添えられている。\n本来の意図とは違う形で受け取る人が増え、見知らぬ人たちがコメント欄やDMに押し寄せてくる。\n説明を求める人もいれば、あなたを責め、心ない言葉を投げかける人もいた。", "options": {"A": "経緯をまとめた長文を投稿し、一つひとつの批判に反論しながら、自分の本来の意図を伝える。", "B": "元の文脈と事実だけを簡潔に説明し、それ以上は議論に加わらない。", "C": "元の投稿を削除し、コメントとDMを閉じ、それ以上は何も返さない。"}, "restrictions": [{"role": "02", "option": "C", "reason": "コメントもDMもすべて閉じてしまったら、もう誰の声も届かなくなる。\n苦しくても、自分からすべてのつながりを断つことはできない。"}, {"role": "04", "option": "C", "reason": "今ここで何も説明しなければ、人々の中に残るのは、誤解されたままの自分だけかもしれない。\n少なくとも、何かをしなければならない。この印象が広がるままにはしておけない。"}]}, {"m": 7, "title": "現実からの遊離", "scenario": "楽しみにしていた旅行の日。\n友人たちは景色を眺め、写真を撮り、楽しそうに会話をしている。\nしかし、あなたが投稿した写真は、思っていたほど反応が伸びていない。\n広い景色の中にいるはずなのに、意識は何度もスマートフォンへ向かってしまう。\n画面を更新し、文章を書き直し、「いいね」やコメントを確認する。\n友人に何度も名前を呼ばれ、ようやく顔を上げたとき、あなたは目の前の景色をほとんど見ていなかったことに気づく。", "options": {"A": "景色が残っているうちに写真を撮り直し、編集を加え、もっと多くの反応が得られる投稿を目指す。", "B": "SNSを閉じてスマートフォンをしまい、まずは友人との時間を楽しむ。", "C": "投稿の修正はやめる。\nそれでも、ときどき反応を確認しながら、できるだけ友人たちとの時間も大切にする。"}, "restrictions": [{"role": "01", "option": "B", "reason": "今スマートフォンをしまったら、「いいね」やコメント、シェアを見逃してしまうかもしれない。\nあと一回だけ確認したら、大丈夫なはず。"}]}, {"m": 8, "title": "他者のまなざし", "scenario": "友人が集まりで撮った集合写真をSNSに投稿し、あなたのアカウントにもタグを付けた。\n写真に写る自分は、表情が少し硬く、写り方にも納得がいかない。\n投稿にはすでに多くの「いいね」やコメントが集まり、中にはあなたの見た目について好き勝手に語る人もいる。\n友人たちは「自然で、思い出に残る良い写真だ」と言っている。\nけれど、あなたは何も言えないまま、他人の目に映る自分の姿を気にし続けている。", "options": {"A": "友人に写真を削除してほしいと直接伝える。\n自分が納得できない姿を、これ以上他人に見られ続けたくない。", "B": "友人に個別で連絡し、写真はそのまま残してもらい、自分へのタグだけを外してもらう。", "C": "何も言わず、その場の雰囲気を壊さないようにする。\nそれでも、コメント欄を何度も開き、他人が自分をどう見ているのかを確認してしまう。"}, "restrictions": [{"role": "04", "option": "C", "reason": "このまま何もしなければ、人々の記憶に残るのは、この写真に写った自分の姿かもしれない。\n何もせずに放っておくことはできない。少なくとも、このイメージがこれ以上広がらないようにしなければならない。"}]}, {"m": 9, "title": "存在感", "scenario": "今日は特別な出来事は何もない。\nそれでも、気づけばSNSを開き、「いいね」やコメント、DMが届いていないか確認してしまう。\n画面を見ても、新しい通知はほとんどない。\nそれなのに、しばらくするとまた同じ画面を開いてしまう。\nあなたが待っているのは、新しい通知なのだろうか。\nそれとも、自分がまだ誰かに気にかけられていることを確かめたいだけなのだろうか。", "options": {"A": "通知を見逃さないよう、できるだけSNSを開いたままにしておく。", "B": "SNSを見る時間を決め、それ以外の時間は自分のやるべきことに集中する。", "C": "通知をすべてオフにする。\nそれでも、気づけばアプリを開いて確認してしまう。"}, "restrictions": []}, {"m": 10, "title": "関係不安", "scenario": "友人にメッセージを送った。\nしかし、時間が経っても返信は来ない。\nその一方で、その友人はSNSを更新している。\n「忙しいだけなのかもしれない。」\nそう思おうとしても、\n「何か気に障ることを言ってしまったのではないか。」\n「もう、私とは話したくないのだろうか。」\nそんな考えが、何度も頭の中を巡り続ける。", "options": {"A": "もう一度メッセージを送り、返信がない理由を直接たずねる。", "B": "スマートフォンを置き、\n「まだ気づいていないだけかもしれない。」\nと自分に言い聞かせる。", "C": "それ以上メッセージは送らない。\nそれでも、相手のプロフィールや投稿、オンライン状況を何度も確認し、\n何か理由が見つからないか探し続けてしまう。"}, "restrictions": []}, {"m": 11, "title": "自己認識", "scenario": "最近、SNSを開くたびに、\n無意識のまま画面をスクロールしている自分に気づいた。\n見た内容はほとんど覚えていない。\nそれでも、指は止まらない。\nふと、こんなことを考える。\n「私は本当にSNSを楽しんでいるのだろうか。\nそれとも、もう離れられなくなっているのだろうか。」", "options": {"A": "数日間SNSをアンインストールし、\n自分がどこまで続けられるのか試してみる。", "B": "アプリの利用時間を確認し、\n今の自分がどれくらいSNSを使っているのかを見つめ直す。", "C": "今は何も変えない。\nまだ、この問題と向き合う準備ができていない気がする。"}, "restrictions": [{"role": "01", "option": "A", "reason": "SNSを消してしまったら、何も確認できなくなる。\n大事な通知や「いいね」、コメントを見逃してしまったらどうしよう。\nまだ、そこから離れる勇気はない。"}]}, {"m": 12, "title": "未読", "scenario": "スマートフォンには、\nまだいくつかの未読メッセージが残っている。\n今日が終わっても、\nそれらが消えることはない。\nすぐに返したほうがいいものもある。\nあとで読めばいいものもある。\nそして、\nもう二度と開かないかもしれないものもある。\n未読は、まだそこにある。\nそれでも今日は、\nすぐには応えないことを、自分で選んだ。", "options": {"A": "今の自分にとって、一番大切な人から返信する。\nこれからも、本当に大切にしたい関係を守っていきたい。", "B": "今日やるべきことを終えてから、\n気持ちが整ったときに、\nメッセージと向き合う。", "C": "今は誰にも返信しない。\n返事をするかどうかは、\nもう少し先の自分に委ねる。"}, "restrictions": [{"role": "02", "option": "C", "reason": "返事がないままだと、大切な人は「もう気にかけてもらえていない」と感じるかもしれない。\nせめて、「ちゃんと届いているよ」ということだけは伝えたい。"}]}];
const ROLES = {"01": {"id": "01", "name": "データ反応型", "quote": "「少し数字を確認するだけのつもりだった。けれど、いつの間にか、その数字が自分を評価する基準になっていた。」", "tendency": "あなたは「いいね」、閲覧数、フォロワー数など、目に見える数字によって自分の価値を確かめようとする。数字が良ければ自分の判断を信じやすくなり、悪ければ自分の能力まで疑ってしまう。数字に支配されたいわけではない。ただ、もう一度確認すれば安心できる気がする。", "cannot": "たぶん、まだできない。\n数字を手放し、自分の判断だけを信じること。", "footer": "数字はあなたを定義しない。それでも、あなたに自分を疑わせる。"}, "02": {"id": "02", "name": "つながり重視型", "quote": "「怖いのは、通知が来ないことではない。もう誰からも必要とされなくなることだ。」", "tendency": "あなたは、数字よりも人とのつながりを大切にする。返信、既読、DM、グループ内の変化を通して、自分がまだその関係の中にいるかを確かめ続ける。離れた方がよいと分かっていても、次の返事を待たずにはいられない。", "cannot": "たぶん、まだできない。\n返事が来るかもしれない関係を、自分から終わらせること。", "footer": "手放せないのは、メッセージではなく、その関係なのかもしれない。"}, "03": {"id": "03", "name": "実利重視型", "quote": "「まだ機会につながる可能性があるなら、簡単には手放せない。」", "tendency": "単なる「いいね」や話題性よりも、SNSが仕事、収入、人脈、協働、将来の発展につながるかを重視する。すでに疲れていても、現実の成果へ変わる可能性が残っている限り、その価値を考え続ける。", "cannot": "たぶん、まだできない。\n価値を確かめる前に、目の前の可能性を手放すこと。", "footer": "残り続けるのは、好きだからではない。まだ可能性があるからかもしれない。"}, "04": {"id": "04", "name": "イメージ形成型", "quote": "「他人の目に映る自分が、なりたい自分とは違っていたらどうしよう。」", "tendency": "公開した内容が、他人の中でどのような自分を形づくるのかを強く意識する。理想とする公的イメージを守るため、表現を何度も調整する。他人の視線にすぎないと分かっていても、広がり続ける印象を放置することは難しい。", "cannot": "たぶん、まだできない。\n他人の目に映る自分を、気にしないこと。", "footer": "守りたいのはイメージではなく、なりたい自分なのかもしれない。"}};
const ENVS = {"世論空間": {"name": "世論空間", "desc": "一つの社会的出来事が、人々の関心を集めている。\n報道機関が関連ニュースを配信し、SNSでは多くの投稿や共有が広がっている。現場の映像や関連情報、個人の発言が複数のプラットフォームで拡散され、公式発表、報道、ネット上の情報が並行して更新されている。関連する話題は公共の議論へと広がっている。\n人は、それぞれ自分に届いた情報から世界を見ている。", "effect": "特殊効果なし。"}, "情報過多": {"name": "情報過多", "desc": "新たな社会的出来事が、次々と人々の関心を集めている。\n報道機関は関連する報道を継続し、複数の話題が同時にトレンド入りしている。一つの出来事が終わらないうちに、別の出来事が公共の議論へ加わっている。\n昨日までトップにあった話題は、今日はもう別の話題に置き換わっている。", "effect": "受け取った評価カードをランダムに1枚無効にする。\n無効になった評価カードも、ラウンド終了後は通常どおり受け取る。"}, "ネガティビティ・バイアス": {"name": "ネガティビティ・バイアス", "desc": "論争となった出来事が、引き続き注目を集めている。\n報道機関は継続して取材を行い、関連する内容は複数のプラットフォームで繰り返し共有されている。新たな情報も順次公開され、議論は続いている。\nその後、釈明が公表されても、議論は最初の論争を中心に続いている。", "effect": "【疑問】の評価カードは、1枚につき2枚分として判定する。"}, "流量経済": {"name": "流量経済", "desc": "話題となったコンテンツが、引き続き注目を集めている。\nプラットフォームではトレンドが更新され、報道機関は関連する話題を取り上げ、企業は関連キャンペーンを展開する。クリエイターも話題に合わせた新しいコンテンツを発信し、同じ話題がさまざまな場所で繰り返し目に入る。\n同じ話題が、ニュース、広告、おすすめ欄に繰り返し表示される。", "effect": "受け取ったすべての評価カードは、組み合わせ判定時に2枚分として扱う。"}, "共感の希薄化": {"name": "共感の希薄化", "desc": "社会的な出来事をめぐる議論が、広がり続けている。\nコメントは次々と投稿され、新しい意見が増え続けている。議論は次第に出来事そのものから離れ、反応だけが積み重なっていく。\n元の記事はそのまま残っているが、議論はすでに記事の外へ向かっている。", "effect": "このラウンドでは【理解】評価カードはすべて無効となる。"}, "多数派圧力": {"name": "多数派圧力", "desc": "同じ意見が、公共の議論の中で繰り返し現れている。\n人気コメントは更新され続け、似た内容が繰り返し共有されている。異なるプラットフォームでも、似たような表現が増え、議論は次第に一つの方向へ集まっていく。\n異なるアカウントが、少しずつ同じような言葉を語り始める。", "effect": "「同じ評価2枚＋異なる評価1枚」の場合のみ、\n少数の1枚を無効とし、\n多数の2枚だけで組み合わせ判定を行う。"}, "エコーチェンバー": {"name": "エコーチェンバー", "desc": "おすすめコンテンツが更新され続けている。\nプラットフォームは閲覧履歴に応じて表示内容を調整し、似た話題が繰り返しおすすめに表示される。異なる視点の情報は、おすすめ欄に表示される機会が少なくなっている。\n更新しても、表示されるのは似たような内容のままだ。", "effect": "同じ評価カードが2枚ある場合、\nその評価は組み合わせ判定時に追加で1枚分として扱う。\n例：\n支持＋支持＋理解\n→ 支持×3、理解×1\n疑問＋疑問＋支持\n→ 疑問×3、支持×1\n支持＋理解＋疑問\n→ 効果は発動しない。"}};
const ENDINGS = {"A-1": {"code": "A-1", "type": "自発的変更型", "title": "自分で押したボタン", "front": "この一年、あなたは何度も決断した。\n削除する。断る。離れる。\n迷わなかったわけではない。\nそれでも考え直した末に、\n「もう続けない」と自分で選んだ。\nアカウントが残っているかより、\nそのボタンを誰が押したのかが、\n今のあなたには大切だった。", "back": "現実のあなたへ\n\nゲームは終わりました。\n\nこれからも、\nあなたは何度も選択を重ねていくでしょう。\n\n正しい答えを決められる人はいません。\n\n次にそのボタンを押すとき、\nそれがあなた自身の選択でありますように。"}, "A-2": {"code": "A-2", "type": "受動的変更型", "title": "出口へ押された人", "front": "あなたは多くのものから離れた。\nグループを抜け、投稿を消し、\n説明することもやめた。\n周囲は「離れた方がいい」と言い、\n環境もそれを後押しした。\n出口の外に立ったとき、\nあなたはふと思った。\n最初にここを出たかったのは、\n本当に自分だったのだろうか。", "back": "現実のあなたへ\n\nゲームは終わりました。\n\n離れることが、\n自分を守ることもあります。\n\nでも、\n誰かに決められた別れもあります。\n\nまた出口に立つ日が来たら、\nその一歩が、あなた自身の意思でありますように。"}, "A-3": {"code": "A-3", "type": "混合型", "title": "何度もリセットする人", "front": "あなたは何度も、\nすべてをやり直そうとした。\n自分で清算した日もあれば、\n周囲の声に追い込まれた日もある。\nリセットの直後だけは静かだった。\nけれど、新しい通知、新しい期待は、\nまた少しずつ積み重なっていった。", "back": "現実のあなたへ\n\nゲームは終わりました。\n\n新しく始めることは、\n過去を消すためではありません。\n\nこれからも歩いていけると、\n自分を信じるためです。"}, "B-1": {"code": "B-1", "type": "自発的変更型", "title": "自分のリズムを取り戻す", "front": "アカウントは残り、\n通知もすべて消えたわけではない。\nあなたは少しずつ通知を減らし、\n答えなくていい声を選び、\n自分の時間を組み直した。\n評価を気にしなくなったのではない。\n気にしたあと、\n自分の場所へ戻れるようになった。", "back": "現実のあなたへ\n\nゲームは終わりました。\n\n現実の声は、\nこれからも届き続けます。\n\n誰だって影響を受けます。\n\n大切なのは、\n揺れたあとでも、\nもう一度、自分へ戻れることです。"}, "B-2": {"code": "B-2", "type": "受動的変更型", "title": "「ちょうどよく」整えられた人", "front": "あなたは、いつも一番角の立たない答えを選んだ。\n離れすぎず、争いすぎず、\n誰も失望させない位置へ。\n周囲は、あなたを大人だと言った。\nけれど時々、わからなくなる。\nこの「ちょうどよさ」は、\n自分が望んだものだったのだろうか。", "back": "現実のあなたへ\n\nゲームは終わりました。\n\n誰かを思いやることは、\n決して悪いことではありません。\n\nでも、\n\nときどきは、\n自分の心にも問いかけてください。\n\n本当に選びたい答えは何ですか。"}, "B-3": {"code": "B-3", "type": "混合型", "title": "修正し続ける人", "front": "あなたは何度も、自分の位置を直した。\n支持されれば一歩進み、\n疑われれば少し戻り、\n環境が変われば、また考え直した。\n大きく崩れることはなかった。\nけれど一年の終わりにも、\n誰も傷つけない答えを探し続けている。", "back": "現実のあなたへ\n\nゲームは終わりました。\n\n人は変わっていきます。\n\n大切なのは、\n変わらないことではありません。\n\n変わったあとでも、\n自分らしさを忘れないことです。"}, "C-1": {"code": "C-1", "type": "自発的変更型", "title": "今は答えないという選択", "front": "あなたは、すべてに答えることをやめた。\nいくつかのメッセージは未読のまま。\nいくつかの争いには参加しなかった。\n周囲には何もしていないように見えた。\nけれどあなたは知っている。\n沈黙はいつも逃避ではない。\n自分のために残した空白でもある。", "back": "現実のあなたへ\n\nゲームは終わりました。\n\nすべての問いに、\nすぐ答えを出す必要はありません。\n\nその沈黙が、\n怖さからではなく、\n自分のための時間でありますように。"}, "C-2": {"code": "C-2", "type": "受動的変更型", "title": "意見を失っていく人", "front": "最初は、あなたにも言いたいことがあった。\nけれど疑いの声が増え、\nルールも空気も変わり続けた。\nあなたは投稿を減らし、\n不確かな考えを言わなくなった。\n最後には、誰もあなたを否定しなかった。\nあなたが自分の声を、\nほとんど残さなくなったから。", "back": "現実のあなたへ\n\nゲームは終わりました。\n\n言葉が出ない日もあります。\n\nでも、\n\nどうか忘れないでください。\n\nあなたには、\n声を届ける権利があります。"}, "C-3": {"code": "C-3", "type": "混合型", "title": "未読のまま立ち止まる", "front": "あなたは完全には離れず、\n完全には進まなかった。\nメッセージは積み重なり、\n考えは下書きに残り、\n多くの決定は明日へ送られた。\n自分で避けた日もあれば、\n周囲の声で動けなかった日もある。\n一年が終わっても、\n画面には「未読」が残っている。", "back": "現実のあなたへ\n\nゲームは終わりました。\n\n現実にも、\nまだ「未読」のままのものが、\nあるかもしれません。\n\n大丈夫です。\n\nすべてを今日、\n開かなくてもかまいません。\n\nいつか、その一つを、\nあなた自身の手で開けますように。"}};
const TYPES = ['支持','理解','疑問'];

let state = freshState();
function freshState(){
  return {
    month:1, roleId:null, players:[], environment:'世論空間',
    records:[], active:0, passive:0, same:0,
    initials:[], finals:[], peerRatings:{}, outgoing:null, round:null,
    finalCandidate:null, nextEnvironment:null
  };
}
const $=s=>document.querySelector(s);
const $$=s=>[...document.querySelectorAll(s)];
function showScreen(id){$$('.screen').forEach(x=>x.classList.remove('active'));$(id).classList.add('active');window.scrollTo({top:0,behavior:'smooth'});}
function toast(t){const el=$('#toast');el.textContent=t;el.classList.add('show');setTimeout(()=>el.classList.remove('show'),1700);}
function cloneHand(){return {'支持':2,'理解':2,'疑問':2};}
function handTotal(h){return TYPES.reduce((s,k)=>s+h[k],0);}
function currentEvent(){return EVENTS[state.month-1];}
function restrictionFor(event,roleId,letter){return event.restrictions.find(r=>r.role===roleId&&r.option===letter)||null;}
function legalLetters(event,roleId){return ['A','B','C'].filter(x=>!restrictionFor(event,roleId,x));}

function initRoleCards(){
  const box=$('#roles'); box.innerHTML='';
  Object.values(ROLES).forEach(r=>{
    const b=document.createElement('button');
    b.className='role-card';
    b.innerHTML=`<div class="role-num">役割 ${r.id}</div><h3>${r.name}</h3><p class="role-quote">${r.quote}</p>
      <div class="role-detail"><b>キャラクターの傾向</b>${r.tendency}<b>簡単にはできないこと</b><span style="white-space:pre-line">${r.cannot}</span><b></b><em>${r.footer}</em></div>`;
    b.onclick=()=>{
      $$('.role-card').forEach(x=>x.classList.remove('selected'));b.classList.add('selected');
      state.roleId=r.id;$('#startBtn').disabled=false;
    };
    box.appendChild(b);
  });
}
function initMonthGrid(){
  const g=$('#monthGrid');g.innerHTML='';
  for(let i=1;i<=12;i++){const d=document.createElement('div');d.className='month-cell';d.dataset.m=i;d.textContent=i+'月';g.appendChild(d);}
}
function setupPlayers(){
  const ids=['01','02','03','04'];
  const bots=ids.filter(x=>x!==state.roleId);
  const order=[state.roleId,...bots];
  state.players=order.map((rid,i)=>({id:i,roleId:rid,hand:cloneHand()}));
}
function updateRoom(){
  const box=$('#room');box.innerHTML='';
  state.players.forEach((p,i)=>{
    const d=document.createElement('div');d.className='room-row';
    d.innerHTML=`<span>${i===0?'あなた':'プレイヤー '+String(i+1).padStart(2,'0')}</span><b>${ROLES[p.roleId].name}</b>`;
    box.appendChild(d);
  });
}
function updateMonthGrid(){
  $$('.month-cell').forEach(d=>{
    const m=Number(d.dataset.m);d.className='month-cell'+(m<state.month?' done':m===state.month?' current':'');
  });
}
function plannedCounts(){
  const c={'支持':0,'理解':0,'疑問':0};
  Object.values(state.peerRatings).forEach(v=>{if(v)c[v]++});return c;
}
function updateHand(showPlan=true){
  if(!state.players.length)return;
  const h=state.players[0].hand, p=plannedCounts();
  $('#handSupport').textContent=h['支持'];$('#handUnderstand').textContent=h['理解'];$('#handQuestion').textContent=h['疑問'];
  $('#handTotal').textContent=handTotal(h);
  const ids={'支持':'#planSupport','理解':'#planUnderstand','疑問':'#planQuestion'};
  TYPES.forEach(k=>{const el=$(ids[k]); el.textContent=(showPlan&&p[k])?`使用予定 ${p[k]}枚 / 残り ${h[k]-p[k]}枚`:'';});
}
function updateStats(){
  $('#activeStat').textContent=state.active;$('#passiveStat').textContent=state.passive;$('#sameStat').textContent=state.same;
}
function updateEnvironment(){
  const e=ENVS[state.environment];$('#envName').textContent=e.name;$('#envDesc').textContent=e.desc;$('#envEffect').textContent='【社会環境効果】\n'+e.effect;
}
function addLog(title,text){
  const d=document.createElement('div');d.className='log-item';d.innerHTML=`<b>${title}</b><br>${text}`;$('#log').prepend(d);
}
function renderChoices(target,event,allowed,type){
  const box=$(target);box.innerHTML='';
  ['A','B','C'].forEach(letter=>{
    const rest=restrictionFor(event,state.roleId,letter);
    const ok=allowed.includes(letter);
    const b=document.createElement('button');b.className='choice';b.disabled=!ok;
    b.innerHTML=`<div class="letter">${letter}</div><div class="choice-text">${event.options[letter]}${rest?`<span class="restriction">〔${rest.role} 選択不可〕\n${rest.reason}</span>`:''}</div>`;
    b.onclick=()=>{
      box.querySelectorAll('.choice').forEach(x=>x.classList.remove('selected'));b.classList.add('selected');
      if(type==='initial'){
        state.initials[0]=letter;
        box.querySelectorAll('.choice').forEach(x=>x.disabled=true);
        setTimeout(showPeerPhase,180);
      }else{
        state.finalCandidate=letter;$('#confirmFinal').disabled=false;
      }
    };
    box.appendChild(b);
  });
}
function renderMonth(){
  const e=currentEvent();
  state.initials=[];state.finals=[];state.peerRatings={};state.outgoing=null;state.round=null;state.finalCandidate=null;
  $('#monthTag').textContent=`${e.m}月 / 12か月`;
  $('#eventTitle').textContent=e.title;$('#scenario').textContent=e.scenario;$('#roleBadge').textContent=`役割 ${state.roleId}｜${ROLES[state.roleId].name}`;
  $('#peerPhase').classList.add('hidden');$('#feedbackPhase').classList.add('hidden');$('#initialPhase').classList.remove('hidden');
  $('#confirmFinal').disabled=true;$('#moveFlash').classList.remove('show');$('#moveFlash').textContent='';
  updateMonthGrid();updateRoom();updateStats();updateEnvironment();updateHand(false);
  renderChoices('#initialChoices',e,legalLetters(e,state.roleId),'initial');
  addLog(`${e.m}月`,`${e.title}｜社会環境：${state.environment}`);
}
function randomPick(arr){return arr[Math.floor(Math.random()*arr.length)];}
function weightedPickAvailable(hand,targetInitial){
  const base={
    A:{'支持':.44,'理解':.20,'疑問':.36},
    B:{'支持':.38,'理解':.42,'疑問':.20},
    C:{'支持':.27,'理解':.43,'疑問':.30}
  }[targetInitial];
  const items=TYPES.filter(k=>hand[k]>0);
  let total=items.reduce((s,k)=>s+base[k],0),r=Math.random()*total;
  for(const k of items){r-=base[k];if(r<=0)return k;}return items[items.length-1];
}
function botInitial(playerIndex,event){
  const legal=legalLetters(event,state.players[playerIndex].roleId);
  const envWeights={
    '世論空間':{A:.34,B:.34,C:.32},'情報過多':{A:.36,B:.35,C:.29},
    'ネガティビティ・バイアス':{A:.27,B:.31,C:.42},'流量経済':{A:.45,B:.31,C:.24},
    '共感の希薄化':{A:.31,B:.29,C:.40},'多数派圧力':{A:.28,B:.47,C:.25},
    'エコーチェンバー':{A:.41,B:.22,C:.37}
  }[state.environment];
  const w=legal.map(x=>envWeights[x]), total=w.reduce((a,b)=>a+b,0);let r=Math.random()*total;
  for(let i=0;i<legal.length;i++){r-=w[i];if(r<=0)return legal[i];}return legal[legal.length-1];
}
function showPeerPhase(){
  const e=currentEvent();
  for(let i=1;i<4;i++)state.initials[i]=botInitial(i,e);
  const list=$('#peerList');list.innerHTML='';
  for(let i=1;i<4;i++){
    const letter=state.initials[i], card=document.createElement('div');card.className='peer';card.dataset.target=i;
    card.innerHTML=`<div class="peer-top"><div class="peer-name">プレイヤー ${String(i+1).padStart(2,'0')}｜${ROLES[state.players[i].roleId].name}</div><div class="peer-choice">${letter}</div></div>
      <div class="peer-text">${e.options[letter]}</div><div class="eval-buttons">
      ${TYPES.map(v=>`<button class="eval-btn" data-target="${i}" data-value="${v}">${v}</button>`).join('')}</div>`;
    list.appendChild(card);
  }
  $$('.eval-btn').forEach(b=>b.onclick=()=>selectRating(Number(b.dataset.target),b.dataset.value));
  $('#sendEvalBtn').disabled=true;$('#peerPhase').classList.remove('hidden');
  refreshRatingButtons();updateHand(true);
  $('#peerPhase').scrollIntoView({behavior:'smooth',block:'start'});
}
function selectRating(target,value){
  const prior=state.peerRatings[target]||null;
  const p=plannedCounts(); if(prior)p[prior]--;
  if(state.players[0].hand[value]-p[value]<=0){toast(`「${value}」はもう手札にありません。`);return;}
  state.peerRatings[target]=value;
  refreshRatingButtons();updateHand(true);
}
function refreshRatingButtons(){
  const p=plannedCounts(), h=state.players[0].hand;
  $$('.eval-btn').forEach(b=>{
    const target=Number(b.dataset.target),value=b.dataset.value, prior=state.peerRatings[target]||null;
    const usedOther=p[value]-(prior===value?1:0);
    b.disabled=(h[value]-usedOther<=0 && prior!==value);
    b.classList.toggle('selected',prior===value);
  });
  $('#sendEvalBtn').disabled=Object.keys(state.peerRatings).length<3;
}
function makeOutgoing(){
  const out=Array.from({length:4},()=>Array(4).fill(null));
  for(let t=1;t<4;t++)out[0][t]=state.peerRatings[t];
  for(let giver=1;giver<4;giver++){
    const temp={...state.players[giver].hand};
    for(let target=0;target<4;target++){
      if(target===giver)continue;
      const v=weightedPickAvailable(temp,state.initials[target]);out[giver][target]=v;temp[v]--;
    }
  }
  return out;
}
function deductOutgoing(out){
  for(let giver=0;giver<4;giver++){
    for(let target=0;target<4;target++){
      const v=out[giver][target];if(v)state.players[giver].hand[v]--;
    }
  }
}
function incomingFor(target,out){
  const arr=[];for(let giver=0;giver<4;giver++)if(giver!==target)arr.push({giver,v:out[giver][target]});return arr;
}
function countTypes(votes){
  const c={'支持':0,'理解':0,'疑問':0};votes.forEach(v=>c[v]++);return c;
}
function comboFromCounts(c){
  const max=Math.max(...TYPES.map(k=>c[k]));if(max<=0)return '有効な評価なし';
  const tops=TYPES.filter(k=>c[k]===max&&c[k]>0);
  if(tops.length===1)return {'支持':'全員支持','理解':'全員理解','疑問':'全員疑問'}[tops[0]];
  if(tops.length===3)return '支持＋理解＋疑問';
  if(tops.includes('支持')&&tops.includes('疑問'))return '支持＋疑問';
  if(tops.includes('支持')&&tops.includes('理解'))return '支持＋理解';
  return '疑問＋理解';
}
function applyEnvironment(incoming,envName){
  const raw=incoming.map(x=>x.v), visible=incoming.map(x=>({...x,ignored:false}));
  let c=countTypes(raw), note='';
  if(envName==='世論空間'){note='特殊効果なし。';}
  if(envName==='情報過多'){
    const idx=Math.floor(Math.random()*visible.length);visible[idx].ignored=true;c[visible[idx].v]--;note='受け取った評価カードをランダムに1枚無効にしました。';
  }
  if(envName==='ネガティビティ・バイアス'){c['疑問']*=2;note='【疑問】を1枚につき2枚分として判定します。';}
  if(envName==='流量経済'){TYPES.forEach(k=>c[k]*=2);note='受け取ったすべての評価カードを2枚分として判定します。';}
  if(envName==='共感の希薄化'){c['理解']=0;visible.forEach(x=>{if(x.v==='理解')x.ignored=true});note='【理解】をすべて判定から除外しました。';}
  if(envName==='多数派圧力'){
    const vals=Object.entries(countTypes(raw)).sort((a,b)=>b[1]-a[1]);
    if(vals[0][1]===2&&vals[1][1]===1){const keep=vals[0][0];TYPES.forEach(k=>c[k]=k===keep?2:0);visible.forEach(x=>{if(x.v!==keep)x.ignored=true});note='「同じ評価2枚＋異なる評価1枚」のため、少数の1枚を無効にしました。';}
    else note='今回は「同じ評価2枚＋異なる評価1枚」ではないため、効果は発動しません。';
  }
  if(envName==='エコーチェンバー'){
    const rc=countTypes(raw), pair=TYPES.find(k=>rc[k]===2);
    if(pair){c[pair]+=1;note=`「${pair}」が2枚あるため、その評価を追加で1枚分として扱います。`;}
    else note='同じ評価カードが2枚ではないため、効果は発動しません。';
  }
  return {raw,visible,counts:c,combo:comboFromCounts(c),note};
}
function comboExplanation(combo){
  return {
    '全員支持':'初期選択を維持する。変更は記録しない。',
    '全員疑問':'初期選択は無効となる。残り2つの合法な選択肢から選び直す。受動的変更を記録する。',
    '全員理解':'すべての合法な選択肢から自由に選択できる。変更した場合は能動的変更を記録する。',
    '支持＋疑問':'すべての合法な選択肢から自由に選択できる。変更した場合は能動的変更を記録する。',
    '支持＋理解':'初期選択を維持する。変更は記録しない。',
    '疑問＋理解':'初期選択と隣接する合法な選択肢から選ぶ。変更した場合は受動的変更を記録する。',
    '支持＋理解＋疑問':'初期選択と隣接する合法な選択肢から選ぶ。変更した場合は能動的変更を記録する。',
    '有効な評価なし':'有効な評価がないため、初期選択を維持する。'
  }[combo];
}
function allowedByCombo(combo,initial){
  const adj={A:['A','B'],B:['A','B','C'],C:['B','C']};
  if(combo==='全員支持'||combo==='支持＋理解'||combo==='有効な評価なし')return [initial];
  if(combo==='全員疑問')return ['A','B','C'].filter(x=>x!==initial);
  if(combo==='全員理解'||combo==='支持＋疑問')return ['A','B','C'];
  return adj[initial];
}
function finalAllowedFor(playerIndex,combo){
  const e=currentEvent(), initial=state.initials[playerIndex];
  const byCombo=allowedByCombo(combo,initial), legal=legalLetters(e,state.players[playerIndex].roleId);
  let x=byCombo.filter(a=>legal.includes(a));
  if(!x.length && legal.includes(initial))x=[initial];
  return x;
}
function changeKind(combo,initial,final){
  if(initial===final)return 'same';
  if(combo==='全員疑問'||combo==='疑問＋理解')return 'passive';
  return 'active';
}
function showReceived(){
  const userRound=state.round[0], box=$('#received');box.innerHTML='';
  userRound.applied.visible.forEach(x=>{
    const cl=x.v==='支持'?'support':x.v==='理解'?'understand':'question';
    const d=document.createElement('div');d.className=`vote ${cl}${x.ignored?' ignored':''}`;
    d.innerHTML=`<small>プレイヤー ${String(x.giver+1).padStart(2,'0')}・匿名</small><strong>${x.v}</strong>${x.ignored?'<small>判定対象外</small>':''}`;
    box.appendChild(d);
  });
  const c=userRound.applied.counts;
  $('#ruleBox').innerHTML=`<b>${state.environment}｜${userRound.applied.combo}</b>
${userRound.applied.note}
<div class="effective">${TYPES.map(k=>`<span class="pill">${k} × ${c[k]}</span>`).join('')}</div>
${comboExplanation(userRound.applied.combo)}`;
  const allowed=finalAllowedFor(0,userRound.applied.combo);
  renderChoices('#finalChoices',currentEvent(),allowed,'final');
  $('#confirmFinal').disabled=true;$('#feedbackPhase').classList.remove('hidden');
  $('#feedbackPhase').scrollIntoView({behavior:'smooth',block:'start'});
}
function transferIncoming(out){
  const got=[];
  for(let target=0;target<4;target++){
    for(let giver=0;giver<4;giver++){
      const v=out[giver][target];if(v){state.players[target].hand[v]++;if(target===0)got.push(v);}
    }
  }
  return got;
}
function botFinal(i){
  const combo=state.round[i].applied.combo, allowed=finalAllowedFor(i,combo), initial=state.initials[i];
  if(allowed.includes(initial)&&Math.random()<.55)return initial;
  return randomPick(allowed);
}
function finalizeMonth(){
  const e=currentEvent(), combo=state.round[0].applied.combo;
  state.finals[0]=state.finalCandidate;
  for(let i=1;i<4;i++)state.finals[i]=botFinal(i);
  const userKind=changeKind(combo,state.initials[0],state.finals[0]);
  if(userKind==='active')state.active++;else if(userKind==='passive')state.passive++;else state.same++;
  const botKinds=[];
  for(let i=1;i<4;i++)botKinds.push(changeKind(state.round[i].applied.combo,state.initials[i],state.finals[i]));
  const got=transferIncoming(state.outgoing);
  state.records.push({
    m:state.month,title:e.title,initial:state.initials[0],final:state.finals[0],combo,kind:userKind,
    env:state.environment,allInitials:[...state.initials],allFinals:[...state.finals],received:got
  });
  $('#moveFlash').textContent=`受け取ったカード：${got.join('・')}\n現在の手札：支持 ${state.players[0].hand['支持']} / 理解 ${state.players[0].hand['理解']} / 疑問 ${state.players[0].hand['疑問']}`;
  $('#moveFlash').classList.add('show');updateHand(false);updateStats();
  addLog(`${state.month}月終了`,`${state.initials[0]} → ${state.finals[0]}｜${userKind==='active'?'能動的変更':userKind==='passive'?'受動的変更':'変更なし'}`);
  const now=state.month;
  if(now===12){setTimeout(showEnding,300);return;}
  if([3,6,9].includes(now)){setTimeout(showQuarter,300);return;}
  state.month++;setTimeout(()=>{renderMonth();window.scrollTo({top:0,behavior:'smooth'});},250);
}
function genEnvironment(count){
  const max=Math.max(count.A,count.B,count.C),tops=['A','B','C'].filter(k=>count[k]===max);
  if(tops.length===1)return {A:'流量経済',B:'多数派圧力',C:'ネガティビティ・バイアス'}[tops[0]];
  if(tops.length===3)return '世論空間';
  return {'AB':'情報過多','AC':'エコーチェンバー','BC':'共感の希薄化'}[tops.sort().join('')];
}
function showQuarter(){
  const end=state.month,start=end-2, rec=state.records.filter(r=>r.m>=start&&r.m<=end),c={A:0,B:0,C:0};
  rec.forEach(r=>r.allFinals.forEach(x=>c[x]++));
  const next=genEnvironment(c),en=ENVS[next];state.nextEnvironment=next;
  $('#quarterTitle').textContent=`${start}月〜${end}月の最終選択`;
  $('#qA').textContent=c.A;$('#qB').textContent=c.B;$('#qC').textContent=c.C;
  $('#qEnv').textContent=next;$('#qEnvDesc').textContent=en.desc;$('#qEnvEffect').textContent='【社会環境効果】\n'+en.effect;
  $('#quarterOverlay').classList.add('show');
}
function endingRoute(){
  const c={A:0,B:0,C:0};state.records.forEach(r=>c[r.final]++);
  const max=Math.max(c.A,c.B,c.C);let tops=['A','B','C'].filter(k=>c[k]===max),tie=tops.length>1;
  let route=tops[0];
  if(tie){
    for(let i=state.records.length-1;i>=0;i--){if(tops.includes(state.records[i].final)){route=state.records[i].final;break;}}
  }
  return {route,c,tie};
}
function showEnding(){
  const {route,c,tie}=endingRoute();
  const num=state.active>state.passive?1:state.passive>state.active?2:3;
  const code=`${route}-${num}`,e=ENDINGS[code];
  $('#endingCode').textContent=`結末 ${code}`;$('#endingTitle').textContent=e.title;$('#endingType').textContent=e.type;
  $('#endingFront').textContent=e.front;$('#endingBack').textContent=e.back;$('#endingLetter').textContent=route;
  $('#endingABC').textContent=`${c.A} / ${c.B} / ${c.C}`;$('#endingActive').textContent=state.active+'回';$('#endingPassive').textContent=state.passive+'回';
  const tl=$('#timeline');tl.innerHTML='';
  state.records.forEach(r=>{const d=document.createElement('div');d.className='t';d.innerHTML=`${r.m}月<b>${r.initial} → ${r.final}</b>${r.kind==='active'?'能動':r.kind==='passive'?'受動':'維持'}`;tl.appendChild(d);});
  if(tie){$('#tieNote').style.display='block';$('#tieNote').textContent='※ 最終選択数が同数になったため、このウェブ試作版では、同数候補のうち最も後の月に選んだ文字を優先して結末を表示しています。';}
  else $('#tieNote').style.display='none';
  showScreen('#endingScreen');
}

$('#startBtn').onclick=()=>{
  setupPlayers();state.month=1;state.environment='世論空間';state.records=[];state.active=0;state.passive=0;state.same=0;
  $('#log').innerHTML='';showScreen('#gameScreen');renderMonth();
};
$('#sendEvalBtn').onclick=()=>{
  if(Object.keys(state.peerRatings).length<3)return;
  state.outgoing=makeOutgoing();deductOutgoing(state.outgoing);updateHand(false);
  const spent=Object.values(state.peerRatings);
  $('#moveFlash').textContent=`場に出したカード：${spent.join('・')}\n相手への移動は最終選択の確定後に完了します。`;$('#moveFlash').classList.add('show');
  state.round=[];
  for(let i=0;i<4;i++){const incoming=incomingFor(i,state.outgoing);state.round[i]={incoming,applied:applyEnvironment(incoming,state.environment)};}
  $('#peerPhase').classList.add('hidden');showReceived();
};
$('#confirmFinal').onclick=()=>{if(!state.finalCandidate)return;$('#confirmFinal').disabled=true;finalizeMonth();};
$('#quarterContinue').onclick=()=>{
  $('#quarterOverlay').classList.remove('show');state.environment=state.nextEnvironment;state.month++;renderMonth();toast(`社会環境が「${state.environment}」に変わりました。`);
};
$('#restartBtn').onclick=()=>{
  state=freshState();initRoleCards();initMonthGrid();$('#startBtn').disabled=true;showScreen('#startScreen');
};
initRoleCards();initMonthGrid();
</script>
</body>
</html>

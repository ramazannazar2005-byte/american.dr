<!DOCTYPE html>

<html lang="en">
<head>
<meta charset="UTF-8">
<meta name="viewport" content="width=device-width, initial-scale=1.0">
<title>An American Tragedy — Creative Tasks</title>
<link href="https://fonts.googleapis.com/css2?family=Playfair+Display:ital,wght@0,400;0,700;0,900;1,400;1,700&family=IM+Fell+English:ital@0;1&family=Courier+Prime:ital,wght@0,400;0,700;1,400&display=swap" rel="stylesheet">
<style>
  :root {
    --ink: #1a1208;
    --paper: #f5eedc;
    --aged: #e8dcc0;
    --rust: #8b2e0f;
    --gold: #c9963a;
    --dark: #0d0905;
    --muted: #6b5d44;
    --accent: #2c4a1e;
  }

- { margin: 0; padding: 0; box-sizing: border-box; }

body {
background: #2a1f0e;
font-family: ‘IM Fell English’, serif;
color: var(–ink);
min-height: 100vh;
padding: 30px 20px;
}

.page-wrapper {
max-width: 900px;
margin: 0 auto;
}

/* ─── NAV TABS ─── */
.tabs {
display: flex;
gap: 4px;
margin-bottom: 0;
justify-content: center;
}
.tab {
background: #3d2a10;
color: var(–aged);
border: 1px solid #5a3d18;
border-bottom: none;
padding: 10px 22px;
cursor: pointer;
font-family: ‘Courier Prime’, monospace;
font-size: 0.8rem;
letter-spacing: 0.12em;
text-transform: uppercase;
transition: all 0.2s;
border-radius: 4px 4px 0 0;
}
.tab:hover { background: #5a3d18; color: var(–paper); }
.tab.active { background: var(–paper); color: var(–ink); border-color: var(–ink); }

/* ─── PANELS ─── */
.panel {
display: none;
background: transparent;
border: 1px solid #8b7355;
padding: 0;
animation: fadeIn 0.4s ease;
}
.panel.active { display: block; }

@keyframes fadeIn { from { opacity: 0; transform: translateY(6px); } to { opacity: 1; transform: none; } }

/* ══════════════════════════════════
TASK 1 — NEWSPAPER
══════════════════════════════════ */
#panel-news {
background:
radial-gradient(ellipse at top left, #fdf0c0 0%, transparent 50%),
radial-gradient(ellipse at top right, #f5d88a 0%, transparent 50%),
radial-gradient(ellipse at bottom left, #e8c97a 0%, transparent 50%),
radial-gradient(ellipse at bottom right, #fae8aa 0%, transparent 50%),
linear-gradient(145deg, #fef5d0 0%, #f7e4a8 35%, #efd490 65%, #f5e2b0 100%);
border: 1px solid #c8a850;
}

.newspaper {
padding: 40px 50px;
background:
repeating-linear-gradient(
0deg,
transparent,
transparent 28px,
rgba(160,130,80,0.07) 28px,
rgba(160,130,80,0.07) 29px
);
position: relative;
}
.newspaper::before {
content: ‘’;
position: absolute;
inset: 0;
background:
radial-gradient(ellipse at 20% 10%, rgba(200,170,100,0.25) 0%, transparent 50%),
radial-gradient(ellipse at 80% 90%, rgba(180,140,80,0.2) 0%, transparent 45%);
pointer-events: none;
}

.newspaper-masthead {
text-align: center;
border-bottom: 4px double var(–ink);
padding-bottom: 18px;
margin-bottom: 6px;
}
.masthead-top {
display: flex;
justify-content: space-between;
align-items: flex-end;
font-family: ‘Courier Prime’, monospace;
font-size: 0.7rem;
letter-spacing: 0.08em;
margin-bottom: 6px;
color: var(–muted);
}
.newspaper-name {
font-family: ‘Playfair Display’, serif;
font-size: 3.6rem;
font-weight: 900;
letter-spacing: -0.02em;
line-height: 1;
color: var(–ink);
}
.masthead-rule {
border: none;
border-top: 1px solid var(–ink);
margin: 8px 0;
}
.masthead-sub {
font-family: ‘Courier Prime’, monospace;
font-size: 0.65rem;
letter-spacing: 0.2em;
text-transform: uppercase;
color: var(–muted);
}

.dateline {
font-family: ‘Courier Prime’, monospace;
font-size: 0.68rem;
letter-spacing: 0.08em;
text-transform: uppercase;
color: var(–muted);
margin: 14px 0;
text-align: center;
}

.headline-zone {
border-top: 3px solid var(–ink);
border-bottom: 1px solid var(–ink);
padding: 16px 0 12px;
margin-bottom: 4px;
}
.kicker {
font-family: ‘Courier Prime’, monospace;
font-size: 0.65rem;
letter-spacing: 0.2em;
text-transform: uppercase;
color: var(–rust);
margin-bottom: 6px;
}
.main-headline {
font-family: ‘Playfair Display’, serif;
font-size: 2.4rem;
font-weight: 900;
line-height: 1.1;
color: var(–ink);
margin-bottom: 8px;
}
.deck {
font-family: ‘Playfair Display’, serif;
font-size: 1.1rem;
font-style: italic;
line-height: 1.5;
color: var(–muted);
}

.byline {
font-family: ‘Courier Prime’, monospace;
font-size: 0.7rem;
letter-spacing: 0.1em;
text-transform: uppercase;
color: var(–muted);
margin: 16px 0 0;
border-top: 1px solid var(–aged);
padding-top: 10px;
}

.article-body {
column-count: 2;
column-gap: 36px;
column-rule: 1px solid #c5b89a;
margin-top: 18px;
font-size: 0.95rem;
line-height: 1.75;
text-align: justify;
}
.article-body p { margin-bottom: 14px; }
.article-body p:first-child::first-letter {
font-family: ‘Playfair Display’, serif;
font-size: 3.8rem;
font-weight: 900;
float: left;
line-height: 0.75;
margin-right: 6px;
margin-top: 8px;
color: var(–rust);
}
.pull-quote {
column-span: all;
border-top: 2px solid var(–ink);
border-bottom: 2px solid var(–ink);
padding: 14px 20px;
margin: 20px 0;
font-family: ‘Playfair Display’, serif;
font-size: 1.25rem;
font-style: italic;
text-align: center;
color: var(–rust);
line-height: 1.5;
}
.verdict-box {
column-span: all;
border: 2px solid var(–ink);
padding: 16px 20px;
margin-top: 20px;
background: var(–aged);
}
.verdict-box h3 {
font-family: ‘Playfair Display’, serif;
font-size: 1rem;
font-weight: 700;
letter-spacing: 0.1em;
text-transform: uppercase;
margin-bottom: 8px;
border-bottom: 1px solid var(–ink);
padding-bottom: 6px;
}
.verdict-box p { font-size: 0.9rem; line-height: 1.6; }

/* ══════════════════════════════════
TASK 2 — TIMELINE
══════════════════════════════════ */
.timeline-panel {
background: var(–ink);
padding: 50px 40px;
}
.timeline-header {
text-align: center;
margin-bottom: 50px;
}
.timeline-header h2 {
font-family: ‘Playfair Display’, serif;
font-size: 2rem;
font-weight: 900;
color: var(–gold);
letter-spacing: 0.05em;
text-transform: uppercase;
}
.timeline-header p {
font-family: ‘Courier Prime’, monospace;
font-size: 0.75rem;
letter-spacing: 0.2em;
color: var(–muted);
margin-top: 8px;
text-transform: uppercase;
}
.timeline-header-rule {
width: 80px;
height: 2px;
background: var(–gold);
margin: 14px auto 0;
}

.timeline {
position: relative;
padding-left: 0;
}
.timeline::before {
content: ‘’;
position: absolute;
left: 50%;
top: 0; bottom: 0;
width: 2px;
background: linear-gradient(to bottom, var(–gold), var(–rust), var(–gold));
transform: translateX(-50%);
}

.t-event {
display: flex;
margin-bottom: 44px;
position: relative;
align-items: flex-start;
}
.t-event:nth-child(odd) { flex-direction: row; }
.t-event:nth-child(even) { flex-direction: row-reverse; }

.t-content {
width: calc(50% - 40px);
background: #241a0b;
border: 1px solid #4a3318;
padding: 18px 20px;
position: relative;
}
.t-event:nth-child(odd) .t-content { margin-right: 40px; text-align: right; }
.t-event:nth-child(even) .t-content { margin-left: 40px; text-align: left; }

.t-dot {
position: absolute;
left: 50%;
transform: translateX(-50%);
width: 18px; height: 18px;
border-radius: 50%;
background: var(–gold);
border: 3px solid var(–ink);
z-index: 2;
top: 18px;
}
.t-event:nth-child(odd) .t-dot { box-shadow: 0 0 0 2px var(–rust); }
.t-event:nth-child(even) .t-dot { box-shadow: 0 0 0 2px var(–accent); background: #c0392b; }

.t-num {
font-family: ‘Courier Prime’, monospace;
font-size: 0.65rem;
letter-spacing: 0.15em;
text-transform: uppercase;
color: var(–gold);
margin-bottom: 4px;
}
.t-title {
font-family: ‘Playfair Display’, serif;
font-size: 1.05rem;
font-weight: 700;
color: var(–paper);
margin-bottom: 6px;
line-height: 1.3;
}
.t-desc {
font-size: 0.875rem;
color: #b0a088;
line-height: 1.65;
font-family: ‘IM Fell English’, serif;
}
.t-tag {
display: inline-block;
font-family: ‘Courier Prime’, monospace;
font-size: 0.6rem;
letter-spacing: 0.12em;
text-transform: uppercase;
padding: 2px 8px;
margin-top: 8px;
border-radius: 2px;
}
.tag-rise { background: #1e3a1e; color: #7ecf7e; }
.tag-love { background: #3a1e2e; color: #cf7eae; }
.tag-doom { background: #3a1e1e; color: #cf7e7e; }
.tag-trial { background: #1e2a3a; color: #7eaecf; }

/* ══════════════════════════════════
TASK 3 — PLAYLIST
══════════════════════════════════ */
.playlist-panel {
background: #0f0f0f;
padding: 50px 40px;
}
.playlist-header {
text-align: center;
margin-bottom: 40px;
}
.playlist-character {
font-family: ‘Courier Prime’, monospace;
font-size: 0.7rem;
letter-spacing: 0.3em;
text-transform: uppercase;
color: #888;
margin-bottom: 6px;
}
.playlist-title {
font-family: ‘Playfair Display’, serif;
font-size: 2.4rem;
font-weight: 900;
font-style: italic;
color: #f0e6d0;
line-height: 1.1;
margin-bottom: 10px;
}
.playlist-subtitle {
font-family: ‘IM Fell English’, serif;
font-style: italic;
color: #888;
font-size: 1rem;
max-width: 400px;
margin: 0 auto;
}
.playlist-rule {
width: 60px; height: 1px;
background: #c9963a;
margin: 18px auto 0;
}

.track-list {
max-width: 680px;
margin: 0 auto;
}
.track {
display: grid;
grid-template-columns: 44px 1fr;
gap: 0 18px;
padding: 20px 0;
border-bottom: 1px solid #1e1e1e;
align-items: start;
transition: background 0.2s;
}
.track:hover { background: #141414; margin: 0 -20px; padding: 20px 20px; }
.track-num {
font-family: ‘Courier Prime’, monospace;
font-size: 1.8rem;
font-weight: 700;
color: #2a2a2a;
line-height: 1;
padding-top: 4px;
text-align: right;
}
.track-info {}
.track-song {
font-family: ‘Playfair Display’, serif;
font-size: 1.15rem;
font-weight: 700;
color: #f0e6d0;
margin-bottom: 2px;
}
.track-artist {
font-family: ‘Courier Prime’, monospace;
font-size: 0.72rem;
letter-spacing: 0.1em;
text-transform: uppercase;
color: #c9963a;
margin-bottom: 12px;
}
.track-reason {
font-family: ‘IM Fell English’, serif;
font-size: 0.92rem;
line-height: 1.7;
color: #888;
font-style: italic;
}
.track-lyric {
display: block;
font-family: ‘Courier Prime’, monospace;
font-size: 0.78rem;
color: #555;
margin-top: 8px;
padding-left: 14px;
border-left: 2px solid #2a2a2a;
line-height: 1.5;
}
.char-tabs {
display: flex;
justify-content: center;
gap: 0;
margin-bottom: 36px;
border: 1px solid #222;
width: fit-content;
margin-left: auto;
margin-right: auto;
}
.char-tab {
padding: 10px 24px;
font-family: ‘Courier Prime’, monospace;
font-size: 0.72rem;
letter-spacing: 0.12em;
text-transform: uppercase;
cursor: pointer;
background: #0f0f0f;
color: #555;
border: none;
transition: all 0.2s;
}
.char-tab + .char-tab { border-left: 1px solid #222; }
.char-tab.active { background: #1a1a1a; color: #f0e6d0; }
.char-tab:hover { color: #f0e6d0; }

.char-playlist { display: none; }
.char-playlist.active { display: block; }

/* Responsive */
@media (max-width: 680px) {
.newspaper { padding: 24px 20px; }
.article-body { column-count: 1; }
.newspaper-name { font-size: 2.4rem; }
.timeline::before { left: 20px; }
.t-event, .t-event:nth-child(even) { flex-direction: column; }
.t-content, .t-event:nth-child(odd) .t-content,
.t-event:nth-child(even) .t-content { width: 100%; margin: 0; text-align: left; margin-left: 44px; width: calc(100% - 44px); }
.t-dot { left: 20px; }
.main-headline { font-size: 1.7rem; }
}
</style>

</head>
<body>
<div class="page-wrapper">

  <!-- TABS -->

  <div class="tabs">
    <button class="tab active" onclick="showPanel('news')">① Newspaper</button>
    <button class="tab" onclick="showPanel('timeline')">② Timeline</button>
  </div>

  <!-- ══════════ PANEL 1: NEWSPAPER ══════════ -->

  <div class="panel active" id="panel-news">
    <div class="newspaper">
      <div class="newspaper-masthead">
        <div class="masthead-top">
          <span>VOL. XLVIII . . . No. 14,302</span>
          <span>ESTABLISHED 1878</span>
          <span>PRICE TWO CENTS</span>
        </div>
        <div class="newspaper-name">The Cataraqui Courier</div>
        <hr class="masthead-rule">
        <div class="masthead-sub">"Truth Serves the Republic" &nbsp;·&nbsp; Cataraqui County, New York State</div>
      </div>

```
  <div class="dateline">Tuesday, October 14, 1924 &nbsp;·&nbsp; Late City Edition</div>

  <div class="headline-zone">
    <div class="kicker">★ MURDER TRIAL — VERDICT REACHED ★</div>
    <div class="main-headline">GRIFFITHS FOUND GUILTY<br>OF FIRST-DEGREE MURDER;<br>SENTENCED TO THE CHAIR</div>
    <div class="deck">Jury deliberates six hours before condemning young factory worker for the drowning death of Roberta Alden on Big Bittern Lake — Defense insists it was accident; Prosecution calls it cold-blooded ambition</div>
  </div>

  <div class="byline">By Wallace P. Sturbridge, Court Correspondent &nbsp;|&nbsp; Special to the Courier</div>

  <div class="article-body">
    <p>Clyde Griffiths, 23, nephew of the prosperous collar manufacturer Samuel Griffiths of Lycurgus, was found guilty late yesterday evening of the murder of Roberta Alden, a mill worker formerly employed at the Griffiths factory, after a trial that has held Cataraqui County in breathless suspense for the better part of three weeks. Judge Frederick Oberwaltzer sentenced the defendant to death by electrocution at Auburn Prison, the execution to be carried out no sooner than ninety days hence.</p>

    <p>The verdict was received with a collective murmur of satisfaction by the crowded gallery, which had swelled each morning to capacity, drawn by the lurid particulars of the case: a love triangle straddling the rigid divisions of American class, the body of a young woman found floating in a remote Adirondack lake, and a defendant whose very face seemed to embody the restless hunger that this republic both cultivates and destroys.</p>

    <div class="pull-quote">"He wanted everything America promised him — and he did not hesitate to kill for it."<br><span style="font-size:0.8rem;letter-spacing:0.12em;font-family:'Courier Prime',monospace;font-style:normal;">— District Attorney Orville W. Mason, closing argument</span></div>

    <p>District Attorney Mason, whose impassioned summation lasted nearly four hours, painted Griffiths as a man consumed by social ambition — a young man who, upon securing the affections of Miss Sondra Finchley, a daughter of Lycurgus society, found his secret involvement with the pregnant Roberta Alden to be an intolerable obstacle. "He planned this excursion to Big Bittern Lake with one purpose," Mason thundered. "To rid himself of the woman who stood between him and everything he desired."</p>

    <p>The prosecution's case rested chiefly on a camera found on the lake's shore — a camera that, when examined, bore a dent consistent with a blow — and on letters, read aloud in their anguished entirety, in which Miss Alden pleaded with Griffiths to fulfil his promises of marriage. The jury also heard from a number of Lycurgus residents who testified to the defendant's social aspirations and his increasing coldness toward Miss Alden in the weeks preceding her death.</p>

    <p>For the defense, Attorneys Belknap and Jephson mounted a spirited, if ultimately unavailing, alternative theory: that Griffiths, overcome by remorse and indecision at the final moment, had not struck Miss Alden at all; that the boat had capsized accidentally; and that his failure to rescue her was the product not of murderous intent but of a paralysed, craven conscience. "He is guilty of weakness," Jephson told the jury. "He is guilty of cowardice. He is not guilty of murder."</p>

    <p>The jury, composed entirely of local farmers and tradesmen, appeared unmoved. After less than two hours of deliberation, they returned with their verdict shortly before nine o'clock in the evening. Griffiths received the verdict without visible expression, staring forward as though already inhabiting some distant, interior place.</p>

    <div class="verdict-box">
      <h3>The Verdict at a Glance</h3>
      <p><strong>Defendant:</strong> Clyde Griffiths, of Lycurgus, N.Y.<br>
      <strong>Charge:</strong> Murder in the First Degree<br>
      <strong>Victim:</strong> Roberta Alden, 22, of Biltz, N.Y.<br>
      <strong>Location of Death:</strong> Big Bittern Lake, Adirondacks, July 8, 1924<br>
      <strong>Verdict:</strong> Guilty &nbsp;·&nbsp; <strong>Sentence:</strong> Death by electrocution<br>
      <strong>Jury Deliberation:</strong> 5 hours, 47 minutes<br>
      <strong>Presiding Judge:</strong> Hon. Frederick Oberwaltzer</p>
    </div>

    <p>Outside the courthouse, a crowd gathered in the October chill awaited the verdict with the patience of those who felt certain of it. When word broke through the heavy wooden doors, a cheer arose that could be heard several streets distant. Sheriff Reilley's deputies were obliged to form a line to allow the prisoner's escort to pass.</p>

    <p>Griffiths's mother, the Reverend Mrs. Ella Griffiths, a street preacher of the evangelical persuasion who had arrived from Denver upon hearing of her son's arrest, wept quietly in the rear of the courtroom. She told this correspondent that she would seek a governor's reprieve and that she had not abandoned hope. "God has not abandoned Clyde," she said. "Whatever the jury says."</p>

    <p>Miss Sondra Finchley, whose identity the court declined to make fully public at the request of her family, did not appear at the trial. Her letters to the defendant, introduced by the prosecution, were read by a court clerk in the flat, emotionless tones appropriate to evidence, which somehow made them more devastating for the listening public than any dramatic performance might have done.</p>

    <p>The case of Clyde Griffiths is, in the view of many observers, more than a simple murder trial. It is an examination of what this nation promises to its young men and what it exacts in return. The defendant came to Lycurgus with nothing but his name and his good looks and the burning certainty that he deserved better than the life into which he had been born. Whether that certainty amounts to motive for murder, or merely to the familiar American condition, twelve men of Cataraqui County have now decided — and decided plainly.</p>
  </div>
</div>
```

  </div>

  <!-- ══════════ PANEL 2: TIMELINE ══════════ -->

  <div class="panel" id="panel-timeline">
    <div class="timeline-panel">
      <div class="timeline-header">
        <h2>An American Tragedy</h2>
        <p>A chronicle of ambition, love, and ruin</p>
        <div class="timeline-header-rule"></div>
      </div>

```
  <div class="timeline">

    <div class="t-event">
      <div class="t-content">
        <div class="t-num">Origin</div>
        <div class="t-title">A Street Preacher's Son</div>
        <div class="t-desc">Clyde Griffiths grows up in poverty, forced by his devoutly religious parents to stand on street corners singing hymns and begging for coins. From childhood he burns with shame and the desire for a different life — beautiful, prosperous, refined.</div>
        <span class="t-tag tag-rise">Beginnings</span>
      </div>
      <div class="t-dot"></div>
    </div>

    <div class="t-event">
      <div class="t-content">
        <div class="t-num">The First Escape</div>
        <div class="t-title">Kansas City — The Green-Davidson Hotel</div>
        <div class="t-desc">Clyde finds work as a bellboy at a glamorous hotel, intoxicated by the luxury he witnesses daily. He falls in with a fast crowd. A reckless joyride ends in the accidental death of a young girl. Clyde flees the city, leaving behind his first life.</div>
        <span class="t-tag tag-rise">Flight</span>
      </div>
      <div class="t-dot"></div>
    </div>

    <div class="t-event">
      <div class="t-content">
        <div class="t-num">The Promised Land</div>
        <div class="t-title">Lycurgus — Uncle Samuel's Factory</div>
        <div class="t-desc">Clyde makes his way to Lycurgus, New York, where his wealthy uncle Samuel Griffiths owns a prosperous collar factory. Hired as a supervisor in the shrinking room, Clyde glimpses — for the first time — the opulent world of the American upper class, which seems almost within reach.</div>
        <span class="t-tag tag-rise">Ambition</span>
      </div>
      <div class="t-dot"></div>
    </div>

    <div class="t-event">
      <div class="t-content">
        <div class="t-num">First Love</div>
        <div class="t-title">Roberta Alden</div>
        <div class="t-desc">Against factory regulations forbidding romance between supervisors and workers, Clyde begins a secret love affair with Roberta Alden — a gentle, earnest farm girl who works under his supervision. He genuinely cares for her, but secretly regards her as beneath his aspirations.</div>
        <span class="t-tag tag-love">Entanglement</span>
      </div>
      <div class="t-dot"></div>
    </div>

    <div class="t-event">
      <div class="t-content">
        <div class="t-num">The Dream</div>
        <div class="t-title">Sondra Finchley</div>
        <div class="t-desc">Clyde is introduced to Sondra Finchley — beautiful, wealthy, effortlessly at home in the world Clyde has always craved. She finds him attractive; he falls desperately in love, not merely with her but with everything she represents. His relationship with Roberta rapidly becomes an unwanted burden.</div>
        <span class="t-tag tag-love">Obsession</span>
      </div>
      <div class="t-dot"></div>
    </div>

    <div class="t-event">
      <div class="t-content">
        <div class="t-num">The Trap Closes</div>
        <div class="t-title">Roberta Is Pregnant</div>
        <div class="t-desc">Roberta discovers she is pregnant and begs Clyde to marry her. He stalls, makes hollow promises, attempts to procure an abortion — all in vain. Her letters grow more desperate. Clyde's mind turns, almost involuntarily, toward a terrible solution: a world in which Roberta simply no longer exists.</div>
        <span class="t-tag tag-doom">Crisis</span>
      </div>
      <div class="t-dot"></div>
    </div>

    <div class="t-event">
      <div class="t-content">
        <div class="t-num">The Plan</div>
        <div class="t-title">Big Bittern Lake</div>
        <div class="t-desc">Clyde persuades Roberta to accompany him on a trip to the Adirondacks, under the pretence of a romantic holiday. He has read a newspaper account of a drowning and a dark fantasy takes shape in his mind. He rents a boat. They row out onto the still, glassy water of Big Bittern Lake.</div>
        <span class="t-tag tag-doom">The Day</span>
      </div>
      <div class="t-dot"></div>
    </div>

    <div class="t-event">
      <div class="t-content">
        <div class="t-num">The Moment</div>
        <div class="t-title">The Capsized Boat</div>
        <div class="t-desc">In the boat, overcome by guilt and Roberta's trusting presence, Clyde loses his nerve — he cannot do it. But the boat capsizes. Roberta cries out, reaching for him. Clyde does not reach back. He swims to shore and disappears into the woods while she drowns. Whether this was murder or abandonment remains the novel's central, unanswerable question.</div>
        <span class="t-tag tag-doom">Death</span>
      </div>
      <div class="t-dot"></div>
    </div>

    <div class="t-event">
      <div class="t-content">
        <div class="t-num">Discovery</div>
        <div class="t-title">Arrested at Sondra's Camp</div>
        <div class="t-desc">Clyde joins Sondra and her friends at a lakeside camp, days of seemingly carefree luxury. But Roberta's body has been found, her letters traced. Deputies arrive and arrest Clyde in full view of the wealthy companions whose regard he had spent everything to earn.</div>
        <span class="t-tag tag-trial">Arrest</span>
      </div>
      <div class="t-dot"></div>
    </div>

    <div class="t-event">
      <div class="t-content">
        <div class="t-num">Judgement</div>
        <div class="t-title">Trial &amp; Conviction</div>
        <div class="t-desc">The trial becomes a spectacle of class and morality. Prosecutor Mason, driven by political ambition, demolishes the defense. Clyde is found guilty of first-degree murder and sentenced to death. The Griffiths family, to protect their name, provides only minimal support.</div>
        <span class="t-tag tag-trial">Verdict</span>
      </div>
      <div class="t-dot"></div>
    </div>

    <div class="t-event">
      <div class="t-content">
        <div class="t-num">The End</div>
        <div class="t-title">Death Row — The Electric Chair</div>
        <div class="t-desc">On death row, Clyde is visited by his mother and a prison chaplain. He dies without ever fully understanding — or confessing — the exact nature of his guilt. The novel closes on his mother, still preaching on street corners, and a small boy — the image of Clyde himself — standing beside her in the cold.</div>
        <span class="t-tag tag-doom">Execution</span>
      </div>
      <div class="t-dot"></div>
    </div>

  </div>
</div>
```

  </div>

</div>

<script>
function showPanel(id) {
  document.querySelectorAll('.panel').forEach(p => p.classList.remove('active'));
  document.querySelectorAll('.tab').forEach(t => t.classList.remove('active'));
  document.getElementById('panel-' + id).classList.add('active');
  event.target.classList.add('active');
}
</script>

</body>
</html>

# Wired L1 Audit — e23 ch8 (session 58, first later-chapter run with full orientation stack)

**Auditor:** fresh-eyes audit agent (no prior context; everything derived from files).
**Scope:** the L1 screenplay-layer run of e23 ch8 (我以狐仙镇百鬼, 1980s 东北 folk horror), built with the FULL wired orientation stack: L0.5 entity ledger + L0.6 cast plan (LEAD/SUPPORTING/EPISODIC + hard on-screen guard) + Phase-4 visual-research directions. Reference contrast: the ch1 A/B runs (l1ab/) were executed WITHOUT the cast plan and reference board.

**Files audited** (base = `experiments/e23-l05-huxian/`):
- Run: `l1wired/l1-prompt-ch8.txt` (brief, 41KB incl. embedded rules/context), `l1wired/l1-output-ch8.yaml` (1 scene C8S1, 26 beats B1–B26, 3 beat_ledger rows BL1–BL3)
- Ground truth: `corpus/ch8.txt` (source), `l1wired/stage1-output-ch8.txt` + `stage2-output-ch8.txt` (fragments 1–6), `run2/story-distillate.json` (ledger), `l06/cast-verdicts-ch1-10.json` (cast plan), `research/reference-board.md` (visual directions), `l1wired/batch-text-ch8.txt` (retrieval corpus), `l1wired/frag-map-ch8.json`
- Convention reference: `l1ab/l1-output-ch1-a.yaml` (unwired ch1 run — actually 9 scenes / 43 beats, not 10/39 as briefed; ch1-b is 10/44)
- Semantics: `.agents/kb/roster-curation-design.md` §3.4–3.5 (verdict schema + L1 precedence rule)

**Method:** full read of brief + output + all ground files; mechanical checks via script (`/home/z/my-project/scripts/wired_ch8_checks.py`: name resolution vs ledger, quote-wrapping, action-length caps, id sequence, camera-term scan, verbatim dialogue diff vs corpus at codepoint level); corpus line-by-line coverage walk (83 source lines → beats/ledger); provenance grep for every visual/state detail in the output (brief hit vs corpus-only hit).

---

## A1 — Rule compliance (rules 1–18 of 【硬性规则】, l1-prompt-ch8.txt:5–23)

**Verdict: PASS** (two brief-design defects found — rule 4 authority conflict, empty 前后章 block — both resolved by the executor without output damage; one borderline granularity note).

| Rule | Check | Result |
|---|---|---|
| 1 场景切分 | 1 scene legal? | **PASS — see A4 for the firm ruling.** Location is single (吴家宅院, courtyard); no beat crosses the building envelope; the only interior transit (爷爷回屋放鸡) is staged from the yard side (B21 `奔向屋门`, B24 `正房屋门砰地推开…冲进院子`), mirroring the corpus's own yard-side perspective (corpus/ch8.txt:77–81). |
| 2 裸台词 | quote-wrapping, colons | **PASS.** All 7 dialogue lines bare text, no wrapping quotes, no colons (mechanical scan: zero violations). Internal quote marks: none needed. |
| 3 □/OCR | source has no □ | N/A — PASS. |
| 4 角色名精确制 | every cast[]/speaker vs naming authority | **PASS mechanically, with a brief defect.** All 7 distinct names in cast/speaker (爷爷, 刘婆子, 老三媳妇, 柳仙, 妖狐眷属, 背有白毛的大黄皮子, 父亲) are ledger canonical names — zero alias forms, zero unknowns (script-verified vs story-distillate.json). **But the brief carries two competing authorities:** rule 4 (l1-prompt-ch8.txt:9) points at 【全局角色列表】 (l.134–141: 尸鬼马老三媳妇/刘婆婆/刘婆婆_柳仙附体/黄皮子狐狸群/背白毛大黄皮子/我爸…), while the 【L0.5 实体台账】 header (l.46) and the 【L0.6 角色取舍】 hard constraint (l.74) both say the ledger is the naming authority. The executor resolved toward the ledger and left a full trail in override_note.changes[1] (l1-output-ch8.yaml:24–28: from 尸鬼马老三媳妇…to 老三媳妇…, provenance 同一指代归一, grounding cites 台账为命名权威 + the possession rule 柳仙附体状态由台账实体柳仙承载). Every rename is correct: 尸鬼马老三媳妇→老三媳妇 (ledger alias 尸鬼/马老三媳妇, story-distillate.json:83–98), 刘婆婆→刘婆子 (alias, :120), 我爸→父亲 (alias, :22), 黄皮子狐狸群→妖狐眷属 (ledger name; 黄皮子 is a registered alias, :48–56), 背白毛大黄皮子→背有白毛的大黄皮子 (canonical; :108–118). The possession handling — cast `[刘婆子, 柳仙]` with speaker 柳仙 (B22, l1-output-ch8.yaml:217–224) — exactly implements the cast plan's possession-voice-with-host rule (cast-verdicts-ch1-10.json:19–22). The stage-1 quasi-character 道具_大烟锅子 is correctly demoted to prop texture in wardrobe_note/action, not a cast unit. **Fix required before full book: rule 4's pointer must name the ledger+取舍表 as the authority (or the 全局角色列表 must be regenerated from the ledger); ch8 only survived this conflict because the executor chose correctly.** |
| 5 冗余与缺口 | filler tags, dropped beats | **PASS.** No filler=true beats (correct — fragments are dense action, nothing padded); dropped novel beats recorded, none silently inserted (BL1/BL2, see A3). |
| 6 场景库一致性 | dressing vs 【全局场景列表】 | **PASS.** 场景列表 assets all carried: 冷月高悬/青砖院墙/门板撞碎散落/正房与屋门口/石磨柴垛 (l1-prompt-ch8.txt:144 → dressing_intent l1-output-ch8.yaml:15–16). Refinements added (老榆树焦痕 from the ledger's 吴家宅院 card, story-distillate.json:150–155; 倒放的长凳 from corpus ch7:77) — legal 细化, no contradiction. The location rename 农家院落→吴家宅院 is override-noted (changes[0], provenance 别名注记, l1-output-ch8.yaml:18–23). |
| 7 连续性 | 衔接前后章 | **PASS-with-notes (output), FAIL (brief).** The 【前后章片段简列】 block is EMPTY in the brief (l1-prompt-ch8.txt:129–130 — header with nothing under it) and batch-text-ch8.txt contains only ch8's own text, so the executor had zero adjacent-chapter material. It still produced correct continuity by leaning on the ledger + whole-book synopsis (wardrobe_note: 同一头七夜连场…全程无人换装, l1-output-ch8.yaml:12–13), but this is the same source that risks future-state leakage (see A2d). Ch8 opens cold on the 砰 crash because the chapter's hook ("这句话刚说完", corpus/ch8.txt:1) had no available antecedent. |
| 8 跨天换装 | single continuous night | N/A — PASS. |
| 9 检索自主权 | use of grep/files | **PASS — exercised.** The output contains two details with NO in-brief source that are corpus-true in ch7: 刀身绑着红布条 (corpus ch7:77 大刀上绑着一个红布条，红的像血; brief grep: 0 hits) and 磨得雪亮 (ch7:59 磨刀石磨的雪亮; brief: 0 hits), plus B1's 爷爷从院心长凳上霍然起身 (ch7:77 爷爷搬了一个长凳，摆放在了院子中间). The declared 检索路径 (l.146–148) only names batch-text-ch8.txt, so these came from broader retrieval — factually correct, but the audit cannot distinguish retrieval from lucky reconstruction; the retrieval-path spec should name the corpus directory explicitly. |
| 10 场景意图 | narrative_focus quality | **PASS.** 78 chars (≤80), one complete sentence, a genuine "why this scene exists" axis — 把吴家的生死从人的血勇移交给看不见的仙家守护 (the power handover from human courage to unseen immortal protection), ending on the act-out function (父亲现身把危机推上顶点). Not a plot recap; it names the scene's dramatic function. |
| 11 slug | format, family reuse | **PASS-with-notes.** 吴家宅院-夜, correct {地点键}-{时段} format, no sequence suffix, minted from the ledger canonical location name. Notes: (a) the brief references 【场景 slug 表】/【场景 slug 别名】 (l.16) but ships NEITHER — the executor had to mint from the ledger; (b) cross-run drift: the unwired ch1-a minted 吴家院子-夜 (l1ab/l1-output-ch1-a.yaml:8) for the same physical set — same family intent, different base key. A slug table keyed to ledger canonical names must ship in every brief, and ch1 must be re-based or normalized at join time. |
| 12b 节拍可拍摄 | granularity, ≤100字 action | **PASS-with-notes.** B1–B26 sequential, every beat a filmable unit with cast/action/dialogue/vo/visual_text/filler fields; max action length 76 chars (B15) — all ≤100. The 26 beats cleanly decompose the battle (door crash→reveal→shout→parley→threat→lunge→guard→swarm→leader-charge→euphoria→reversal→tearing→leader-felled→nausea→advance→strike→fear→尸气→counter→dispatch→eyes→possession→fire-strikes→roosters→flight→father). The single borderline beat is **B4** (l1-output-ch8.yaml:63–71): 刘婆子's entire 125-char parley in one beat. Rule 12b warns against un-splittable monoliths, but also says 台词字数本身不是缺陷; the source is one uninterrupted address with no pause beats to split on, and the dialogue lives in its own array (downstream can sub-cut without touching the beat). Ruled acceptable; flagged so the full-book rules can state a numeric trigger (e.g. dialogue >150 chars must split or justify). |
| 13 编剧层纪律 | no camera language | **PASS.** Mechanical scan of all 26 actions + dressing_intent + narrative_focus for 景别/运镜/机位/构图/镜头/特写/俯拍/仰拍/变焦/跟拍: zero hits. 前景兴趣点/纵深 used exactly as the rule's own template allows. |
| 14 节拍承载 | no beats lost without ledger rows | **PASS-with-note.** Full corpus walk (83 lines → beats): every event/dialogue maps to a beat or a ledger row. BL1 (僵尸/尸鬼 lore, corpus:19–23) and BL2 (下葬认亲, corpus:33) correctly rowed (see A3). Two narrator asides absorbed without rows: 寻常人哪里见过这么邪乎的玩意儿 (corpus:11 — evaluative exclamation, its shock function carried by B2/B3's rendering) and the transition line 还不等那马老三媳妇动手… (corpus:27). 真特么邪性 (corpus:47) was PRESERVED — folded into B14 as 爷爷's inner thought (心里只剩一句：真特么邪性, l1-output-ch8.yaml:153), a defensible POV attribution of a narrator aside (vo 旁白 would have been the more literal carrier). Ruling: asides may be absorbed; recommend the rules state this threshold explicitly. |
| 15 场间状态衔接 | prop positions/存废 | **PASS-with-notes (see A2d).** Within-scene continuity is excellent (door wreckage persists from B1 to B26 被撞碎的院门口残骸之间). The one cross-chapter seam: the 大黑狗 is stationed at the gate as of ch8 (corpus ch7:65 牵到门口; ch9:1 我爸手里还牵着一条大黑狗), yet B26's gate tableau shows 父亲 alone (一道人影). The ch8 fragment itself is silent about the dog, and the brief's 前后章 block is empty, so the executor could not have checked this. Not an output violation — a wiring gap. |
| 16 源文事实纪律 | verbatim quotes, no invention | **PASS — exemplary.** All 7 dialogue lines codepoint-verbatim vs corpus except B4's single documented char (让进→让你, see A3). B22 even follows the corpus punctuation (？U+FF1F + !U+0021) over the fragment's variant (stage2 has ！U+FF01). The 讹字 fix is override-noted with correct provenance (源文笔误订正, l1-output-ch8.yaml:29–33). |
| 17 外形锚点 | fragment anchors → wardrobe/action | **PASS.** Every anchor from 【全局角色列表】 lands in wardrobe_note (l1-output-ch8.yaml:12–13): 尸鬼 浮肿腐烂/白眼/四獠牙/青黑爪/僵直腿; 爷爷 深灰对襟布褂/黑布鞋/灰白短发/宽背大砍刀; 刘婆子 靛蓝斜襟褂/银发挽髻/佝偻干瘦/长杆烟锅; 柳仙附体 state; 群体/大黄皮子 markings; and first-appearance beats re-verify (B2 repeats the corpse's full look). |
| 18 dressing 锚定 | no fragment contradictions | **PASS.** 油灯暖光 vs 青蓝夜 dual system consistent with the era setting (未通电); green eyes become a second light layer only AFTER the swarm enters (B8) — no anachronistic co-presence; the board's snow-world baseline was correctly NOT forced in (ch8 fragments never establish snow) — good restraint. |

---

## A2 — Wiring effects (the point of the test)

**Verdict: PASS-with-notes** — the stack demonstrably shaped the output; one future-state leak found (B16), one continuity seam from the empty 前后章 block.

### (a) Did the 取舍 block's priorities shape narrative_focus / beat weight? YES — visible.

- **LEAD 爷爷 (cast-verdicts:52–63)** carries the scene's human spine across 12 of 26 beats (B1, B3–B7, B14, B16–B18, B20–B21), including the rule-mandated humanizing beat B14 (near-vomit: 弯腰干呕…差点儿吐出来, l1-output-ch8.yaml:150–157) and the full arc 慌→护孙→劈砍失效→受命放鸡. The narrative_focus's axis (人力尽数失效) is precisely the LEAD-frame reading of his failure.
- **LEAD 吴劫** is off-screen (inside, as-of-ch8) but remains the named stake: B5 dialogue 把吴劫那小子叫出来 (verbatim, corpus:15). No future state of his leaks (no 寿衣, no 昏厥, no 八尾狐影 — all correctly withheld as ch9+ material).
- **SUPPORTING 妖狐眷属 as a normalized collective (cast-verdicts:131–142)** gets its full battle function as swarm beats B8, B10–B12, B15 — and, critically, is NOT merged away or individually anthropomorphized.
- **SUPPORTING 背有白毛的大黄皮子 as his own cast unit (cast-verdicts:216–227)** gets solo beats B9 (弓背贴地 charge) and B13 (felled, rolls) — mirroring the cast plan's own corpus citation "ch8:31-43 the charge that she pushes away". Group-vs-member separation is preserved on screen.
- **SUPPORTING hero-props**: 爷爷的大刀 (strike B16, fear-of-the-blade B17, 红布条 continuity) and 刘婆子的大烟锅子 (B19 尸气-counter, B20 chest-strike, B23 fire strikes) each carry their icon function — matching the cast plan's prop verdicts (:342–381).
- The clearest wiring delta vs the unwired run: **ch1-a invented non-ledger cast and dialogue** — 老猎户 speaks an invented line (C1S4 B2 明明断气在这儿了……人呢？, l1ab/l1-output-ch1-a.yaml:168–174) where corpus ch1:13 is pure narration (等老猎户招呼人再去…发现已经不见了踪影), and 围观村民 (not a ledger entity) delivers literalized gossip (C1S7 B2, :351–359) where corpus ch1:49 is indirect speech (有人议论纷纷，说我家…). Rule 16 was IDENTICAL in the ch1-a brief (l1ab/l1-prompt-ch1-a.txt:21), so the ch8 run's zero-invention discipline is at least partly attributable to the wired guard — exactly the failure mode roster-curation-design.md §3.5 (l.177–184) documents ("the l1ab ch1 prototype already films 老猎户 with invented dialogue… until L0.6 exists, L1 briefs must carry an explicit no-new-on-screen-entities guard"). Honest caveat: the A/B is not executor-controlled, so the delta is evidence, not proof.

### (b) Did 视觉参考方向 leave fingerprints in dressing_intent/wardrobe? YES — phrase-level.

| Reference-board direction | Board cite (reference-board.md) | Output fingerprint (l1-output-ch8.yaml) |
|---|---|---|
| 夜戏只剩油灯一点暖光浮在青蓝雪夜里 (G6) | :244 | dressing: 正房窗纸透出堂屋油灯一点暖光，是全场唯一的人间光源 + 青蓝夜色沉底 (:15–16); B24 鸡鸣声划破青蓝的夜 (:237) |
| 「夜里兽群眼睛是唯一光源」这一个念头可用 (G5) | :199, :208–209 | dressing: 满墙满脊绿油油的眼睛如鬼火般次第亮起，成为压过月色的第二重光源 (:16); B8 压过月色 (:103) |
| 寿衣：暗紫底金竹纹…衣料做旧但保留缎面光泽 (G4) | :167 | wardrobe: 寿衣破损褴褛、暗紫底金竹纹缎面仍残存光泽 (:13) — near-verbatim |
| 小脚弓鞋 (G3 体面的老手艺人) | :111, :124 | wardrobe: 小脚弓鞋 (:13) |
| 爷爷：卷刃大刀——刀身卷口、刀柄缠布浸汗渍，拒绝崭新武术刀 (G2) | :85 | wardrobe: 刀柄缠布 (:13); B16 刃口卷了一线 (:169) — see the leak note in (d) |
| 黄鼬S形弓背步态、贴地匍行 (G5) | :213 | B9: 弓背贴地、疾窜如箭 (:111) |
| 院中遭雷劈的老榆树——黑色焦痕 (G6; also ledger 吴家宅院 card) | :260 | dressing: 院心一棵焦痕累累的老榆树 (:16) |
| 冷月高悬/青砖院墙/石磨柴垛 | 场景列表 (brief l.144) | dressing: 冷月高悬、被薄云半掩…青砖院墙、石磨、柴垛 (:16) |

Every fingerprint is present in the brief's 视觉参考方向 block (l1-prompt-ch8.txt:102–108) and carried into the output without any image link or 摹写 phrasing — the block's own no-link rule (l.102) was respected. Restraint equally visible: the board's snow baseline and 堂单/弓鞋特写方案 did NOT leak into a snowless, courtyard-only chapter. **One conflict handled silently:** stage-1's costume card says 穿破烂深色**棉**寿衣 (stage1-output-ch8.txt:13) while the board mandates 缎面寿衣 (G4); the output sided with the board (缎面仍残存光泽) and kept the fragment's 破损褴褛, but left NO override_note for the material swap. Before full book: state the precedence (视觉参考 vs stage-1 设定) and require override_note on material-level conflicts.

### (c) BL3 new-entity-gap (大公鸡) — handled exactly per the guard. PASS.

The roosters are deliberately outside the ledger (consumed-prop rule; run2/story-distillate.json props = 大刀/寿衣/大烟锅子/大黑狗 only, :176–210). The guard (l1-prompt-ch8.txt:74) demands: no invented individual, 群像/画外/旁白 handling, and a beat_ledger row. The output delivers all three: B24 renders them as a flock with NO name and NO individual identity (几只火红大公鸡…昂首齐声啼鸣 — visual sourced from the fragment's own 几只火红大公鸡, stage2 shot 6, not invented), they appear in action only, never in cast[]/speaker, and BL3 (l1-output-ch8.yaml:269–273) records status new-entity-gap with a concrete proposal (增补刘婆子命备的大公鸡实体…与台账大黑狗同法：三只、火红毛色、鸡鸣逼邪). This is the guard's intended behavior, first live fire. **Convention gap exposed:** B24 is the run's only empty-cast beat (cast: [], :235). Mechanically correct (rule 4 forbids non-ledger names in cast), but downstream consumers that assume ≥1 cast member per filmable beat will trip. Define the 群像 convention (bless empty-cast beats with a BL cross-ref, or introduce a reserved extras label).

### (d) ch8-as-of-ch8 state — one leak, several correct withholdings. PASS-with-notes.

The whole-book ledger embeds post-ch8 end-states; the audit checked each against the output:

| Ledger end-state (story-distillate.json) | Chapter of event | ch8 output behavior | Ruling |
|---|---|---|---|
| 老三媳妇 魂魄已被刘婆子打散；尸身拉至后山 | ch10 | absent | correct |
| 刘婆子 额至嘴角长疤、瞎一只眼 | ch10 | absent (wardrobe describes pre-破相) | correct |
| 背有白毛的大黄皮子 遍体血口负伤 | ch10 | absent | correct |
| 妖狐眷属 三十余只战死、葬于院角 | ch10 | absent | correct |
| 吴劫的寿衣 现已被母亲穿上 | ch9 (corpus ch9:27–31) | absent — 寿衣 never mentioned | correct (the ledger's 现已 phrasing is a trap; avoided) |
| 大黑狗 剖腹而死 | ch9 | absent (fragment-silent) | correct not to add; but see the seam below |
| 爷爷的大刀 刃口已卷、被夺走 | ch9 (corpus ch9:27 有些卷刃儿) | **B16: 刃口卷了一线 (l1-output-ch8.yaml:169)** | **LEAK** — corpus ch8:53 says only the blade 反弹…震的手一阵儿发麻; the curl is first narrated in ch9:27. Source of the leak is in-brief: the ledger's state field (头七夜劈尸鬼如劈石、刃口已卷, story-distillate.json:184) and/or the board's 卷刃大刀 signature (G2). Physically plausible, but it is a future state presented as current. |
| 大黑狗 stationed at the gate | ch7:65 牵到门口; ch9:1 still on 父亲's leash | B26 gate tableau: 父亲 alone (一道人影) | seam (under-specification, not a leak) — the dog should be at the gate as of ch8-end; un-checkable by the executor because the 前后章 block was empty |

Also verified as correctly PRIOR (not future): 磨得雪亮 (ch7:59), 红布条 (ch7:77), 锅头烧得通红 (in-fragment, corpus:61), 柳仙附体后衣着不变. The executor demonstrably CAN hold the as-of line (寿衣/破相/血口 all withheld); the 刃口卷 slip shows the ledger's end-state phrasing needs an explicit as-of-chapter rule.

---

## A3 — Fidelity vs corpus ch8

**Verdict: PASS** — strongest dimension.

### Dialogue verbatim (all 7 lines, codepoint-level)

| Beat | Speaker | Corpus line | Result |
|---|---|---|---|
| B3 | 老三媳妇 | 你们害死了我…抵命 | verbatim (corpus:3) |
| B4 | 刘婆子 | 125-char parley | verbatim except exactly ONE char: 让**进**→让**你** (corpus:13, diff at position 115 only) — the documented B4 讹字订正 (override_note changes[2], l1-output-ch8.yaml:29–33; grounding: the whole speech is addressed to 你, 进 is 你's typo). Ruling correct. |
| B5 | 老三媳妇 | 想要我走可以…杀了他 | verbatim (corpus:15) |
| B7 | 爷爷 | 想要我孙子的命…再让你死一次 | verbatim, incl. 老吴头 self-reference (corpus:25) |
| B10 | 刘婆子 | 黄大仙显灵了…… | verbatim incl. ellipsis (corpus:37) |
| B20 | 刘婆子 | 吴老哥，你先回屋里…放出来 | verbatim (corpus:65) — the fragment had CONDENSED this to 吴老哥，快回屋把大公鸡放出来！(stage2 shot 5); the output restored the full corpus line |
| B22 | 柳仙 | 三山皆有主…还敢造次？! | verbatim at codepoint level (？U+FF1F + !U+0021, corpus:73) — follows the corpus over the fragment's ！U+FF01 variant |

The B4 case proves the 原文对照 block working as designed (rule 16: 片段与原文用字冲突时以原文为准 + override 留痕): both B4 and B20/B7 are fragment-condensed → corpus-restored. The unwired ch1-a run, facing narration-only passages, invented literal dialogue instead (C1S4 B2 老猎户; C1S7 B2 围观村民, corpus ch1:13/49).

### Beat-level spot checks (≥6, facts/prop states)

- **B1** (corpus:1): two heavy door panels blast in and shatter — matches; output adds 爷爷从院心长凳上霍然起身 (bench grounded in ch7:77) and 烟锅火星一暗 — embellishments consistent with prior state.
- **B2/B3 ordering**: corpus has the voice FIRST (from outside), then the sighting (corpus:3→5); the FRAGMENT (the layer's actual adaptation object, stage2 shot 1) shows the corpse first, then the shout — the output follows the fragment (B2 reveal → B3 shout+冷颤). Legitimate: the brief's contract is adapt-the-fragments with corpus as fact source.
- **B6** (corpus:17): 一跳四五米/双腿僵直/咚闷响 — all facts present; 僵尸 comparison retained from the fragment (宛如僵尸), the deeper lore rowed as BL1.
- **B12** (corpus:41): 抓住一只黄皮子，扯着双腿从中间撕成两半…大口吞吃，鲜血顺着嘴角滑落 — verbatim-factful; output adds 滴在院砖上洇开 (staging, no fact change).
- **B16–B17** (corpus:53–55): strike → stone-hard skull → rebound → hands numb → she retreats → sniffs the blade → fear flicker — every fact present and correctly ordered; ONLY addition is the leaked 刃口卷了一线 (A2d).
- **B19–B20** (corpus:61–65): red-hot bowl, smoke counters 尸气, chest-strike, the dispatch line — factful; 烟锅已烧得通红 matches the prop's in-fragment state.
- **B24** (corpus:77–81): roosters released, crow — rendered yard-side; corpus itself reports the release from the yard's perspective (那些大公鸡一来到院子里).
- **B26** (corpus:83): 我爸突然出现在了门口 → 父亲…一道人影突然出现; the added 循着院里的动静赶来 is a mild inference (corpus gives no motive) — inert, but the only un-sourced motivational addition in the run.
- **Wardrobe provenance note**: 父亲：粗布短褂 (wardrobe_note) has no in-brief or ch7–ch9 corpus source (grep: 0/0/0/0); its only repo source is ch1's stage-1 card (l1ab/stage1-output-ch1.txt:18). Inert here (he is a silhouette), but wardrobe carry-over should not rely on cross-artifact coincidence — another argument for populating the 前后章 block.

### BL1/BL2 dropped-beat rulings — both genuine.

- **BL1**: the 僵尸/尸鬼 lore (corpus:19–23: 僵尸没有人类的思维…魂魄与僵尸的完美化身，所以这邪物还能口吐人言) — verified absent from all six fragments (stage2 shots 1–6; shot 2 keeps only 宛如僵尸). Correct status dropped-in-fragments; proposal correctly demands verbatim quoting if reinstated.
- **BL2**: the cross-chapter recognition 这只后背上有白毛的黄皮子，便是之前马老三媳妇下葬的时候出现的那只 (corpus:33) — verified absent from shot 3 (which has the charge only). Correct status; proposal offers both a vo route and a no-word costume-reuse route (relying on B9's 后脊一道醒目白色长毛, which is fragment-sourced).

No novel beat was found lost WITHOUT a ledger row beyond the two narrator asides ruled absorbable in A1/rule 14.

---

## A4 — Scene architecture: 1 scene here vs 9 scenes (43 beats) on ch1-a

**Ruling: the 1-scene structure is content-driven and CORRECT — not a compliance failure. Firm position: PASS.**

- **Rule 1 keys splits to 换景 (change of set), not to movement inside a set.** The ch8 battle never changes set: every beat plays inside 吴家宅院's courtyard, and the brief's own 场景列表 defines that one location as containing the gate, walls, roofs, 石磨柴垛, and the 正房门口 (l1-prompt-ch8.txt:144). The action's transit 院门 (B1–B2) → 院心对峙 (B3–B7) → 院墙/屋脊 (B8–B13) → 逼近正房门口 (B15–B18) → 院心缠斗 (B19–B23) → 正房门口 (B24) → 逃向院门口 (B25–B26) is blocking within a single set — the rule's own example (客厅→上楼→客房, l.6) is a room-to-room change, which never happens here.
- **The only candidate split point was the 屋内 transit, and the executor legitimately kept it exterior.** B21 stages 爷爷's dispatch from the yard (奔向屋门…回头一刹那), and B24 stages the release as a door-burst from the courtyard side (正房屋门砰地推开…冲进院子) — no interior content is dramatized, so no interior scene exists to split. This mirrors the corpus's own staging: 此时，爷爷已经回到了屋里…那些大公鸡一来到院子里 (corpus:77–81) — the source itself reports the release from outside. Splitting here would have invented an interior scene the fragments never dramatize.
- **ch1's 9 scenes are equally content-driven.** Chapter 1 spans genuinely different sets and times: 吴家院子-夜 (雷击, C1S1), 吴家堂屋-夜 (产房, C1S2), 后山山洞-夜 (C1S3) and -日 (C1S4), 吴家堂屋-夜 (C1S5), 八里洼山路-夜转晨 (C1S6), 吴家院子-日 (C1S7), 吴家堂屋-日 (C1S8), 村口土路-日 (C1S9) — multi-location, multi-day, montage-friendly material. ch8 is one continuous night action in one location with zero time jumps. 9→1 is the correct shape change, not drift. (Task brief said ch1-a = 10 scenes/39 beats; actual: 9 scenes/43 beats — ch1-b is 10/44.)
- **Density sanity check:** ch8 = 26 beats / 6 fragments / ~2.5k chars of source — comparable coverage ratio to ch1-a (43 beats / 6 fragments / larger chapter); nothing was compressed away that the ledger doesn't account for.

---

## A5 — Verdict and fixes

### Final verdict: **WIRED-VALID**

The full orientation stack works on a later chapter. The three wired components each left verified fingerprints: (1) the L0.5 ledger + L0.6 guard produced 100% ledger-canonical naming with a complete override trail and zero invented entities/dialogue (vs the unwired ch1 run's 老猎户/围观村民 inventions); (2) the cast plan's priorities shaped beat weight (LEAD 爷爷's 12-beat human spine, the collective/leader separation of 妖狐眷属 vs 大黄皮子, both hero-props' icon beats); (3) the reference board's directions carried into dressing/wardrobe at phrase level (油灯一点暖光/青蓝夜、眼睛如鬼火第二光源、暗紫底金竹纹缎面、小脚弓鞋、刀柄缠布、弓背贴地) with correct restraint where the fragments are silent (no snow). The one guard live-fire (BL3 大公鸡) was handled exactly per spec. The executor demonstrably held the ch8-as-of-ch8 line on five of six whole-book end-states.

### Refinements (defects found — none invalidates the run)

1. **B16 future-state leak**: 刃口卷了一线 imports ch9's 卷刃 (corpus ch9:27) / the ledger's end-state 刃口已卷 into ch8, where the source says only the blade rebounded (corpus ch8:53). Fix: add an explicit as-of-chapter rule for ledger state fields ("台账 state 是全书末态；非本章/前章片段可证的状态不得入画"), and/or re-word prop cards as timeline entries.
2. **Rule 4's authority conflict**: rule 4 points at the stage-1 全局角色列表 while the 台账/取舍 blocks say ledger. ch8 resolved correctly; the brief must not rely on executor judgment. Fix: point rule 4 at 台账+取舍表, and regenerate (or demote to costume reference) the 全局角色列表.
3. **Empty 【前后章片段简列】** (l1-prompt-ch8.txt:129–130): forced continuity to lean on the whole-book ledger (the leak source) and left the gate tableau under-specified (大黑狗 per ch7:65/ch9:1 missing from B26; 父亲's wardrobe un-sourced). Fix: populate the block with adjacent-chapter excerpts, or include ch n−1/n+1 in the batch text.
4. **Silent material swap on the 寿衣** (棉→缎面) between stage-1 costume card and the reference board. Fix: state precedence (board > stage-1 设定 is a reasonable default) and require override_note on material conflicts.
5. **群像 convention gap**: B24's empty cast[] is mechanically right but downstream-fragile. Fix: define the convention (bless empty-cast beats with BL cross-ref, or a reserved extras label).
6. **No slug table shipped**: rule 11 references 【场景 slug 表】/【场景 slug 别名】 that don't exist in the brief; cross-run drift already exists (ch1-a 吴家院子-夜 vs ch8 吴家宅院-夜 for the same set). Fix: ship a slug table keyed to ledger canonical names in every brief; re-base ch1 or normalize at join.

### Before this runs on a full book (10 chapters)

- All six refinements above, plus:
- **Fix the truncated L0.6 reason strings** in the brief (l.74–99 — every verdict's reason is cut mid-word, e.g. "her 夺舍 ", "the dem"); the labels and hard constraint survived, but the reasons' budget should be planned (the block is a high-value, low-token component — trim to one line per entity deliberately).
- **State the retrieval corpus explicitly**: the 检索路径 names only batch-text-ch8.txt, yet the output's ch7-true details (红布条/磨得雪亮/长凳) prove wider retrieval happened (or lucky reconstruction). Name `corpus/` as the retrieval root so provenance is auditable.
- **Narrator-aside policy**: define whether evaluative asides (corpus:11) may be absorbed silently or require ledger rows; and prefer vo 旁白 over POV-attribution for asides the adapter wants to keep (B14's 真特么邪性 as 爷爷's inner thought works but is an interpretation).
- **Dialogue-granularity trigger**: give rule 12b a numeric threshold (e.g. >150 chars of dialogue in one beat → split or justify) so B4-style parleys don't drift into un-splittable monoliths on wordier chapters.
- **Executor variance caveat for the A/B claim**: ch1 (unwired) vs ch8 (wired) differ in executor session as well as wiring; before crediting the stack alone, one ch1 re-run with the wired brief (or a ch8 run with the guard ablated) would make the attribution airtight.

**Per-dimension roll-up: A1 PASS · A2 PASS-with-notes · A3 PASS · A4 PASS · overall WIRED-VALID.**

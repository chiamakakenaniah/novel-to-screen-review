# L2 DP-Layer Audit — e23 ch8 (FIRST L2 run on the wired L1, iterate-only first pass)

**Auditor:** fresh-eyes audit agent (no prior context; everything derived from files).
**Scope:** the L2 摄影指导 pass on the ch8 wired L1 script (尸鬼 night assault on 吴家宅院 — 1 scene C8S1, 26 beats B1–B26). Iterate-only mandate: audit whether the stage works and what to refine; full e2e validation deliberately deferred.
**Files audited** (base = `experiments/e23-l05-huxian/`):
- Run: `l1wired/l2-prompt-ch8.txt` (brief: role + 16 rules + frozen L1 YAML + 6 fragments), `l1wired/l2-output-ch8.yaml` (lighting / atmosphere / blocking B1–B26 / 17 camera groups / composition / 14 coverage marks M1–M14)
- Ground truth: `l1wired/l1-output-ch8.yaml` (frozen L1), `corpus/ch8.txt` (source novel), `research/reference-board.md` (Phase-4 visual directions — NOT shipped in the L2 brief; used here for the seam analysis), `l1wired/wired-audit.md` (prior L1 audit, for seam context)
- Convention reference: `experiments/e20-shangcheng-ch7-10-production/run/l2-audit-report-ch9-a.json` + `l2-fix-note-ch7.md` (house audit style: P-severities, evidence/why/fix)

**Method:** full read of brief + output + L1 + corpus; mechanical checks (embedded L1 in brief diffed vs `l1-output-ch8.yaml` — identical, the frozen script carried through unmodified; YAML parse + schema + beat-coverage + mark well-formedness via `/home/z/my-project/scripts/l2_ch8_structure_check.py`; greps for r9 silence-terms, r15 absolute words, hedge words — all zero hits); rule-by-rule walk of r1–r16; fidelity spot-check of 12 beats against L1 + fragments + corpus; light-ledger motivation trace beat by beat.

**B0 structural pre-check: PASS.** 1 scene, all six fields present; blocking keys exactly B1–B26 (== L1 beat ids); 17 camera groups cover all 26 beats exactly once, no dupes, no gaps; 14 marks with sequential ids M1–M14, all kinds in {insert×8, coverage×3, alt_take×3}, all referencing valid beats, all with reasons; no code fences; no `沉默/未开口` (r9), no `唯一/每条/全场最/全章第一/第一次/头一回` (r15), no hedge tokens.

---

## B1 — Rule compliance (r1–r16 of 【硬性规则】, l2-prompt-ch8.txt:7–25)

**Verdict: PASS-with-notes** — 14 of 16 rules clean (several exemplary); 2 P2-class defects (r12 at B15, r9/r10 at B21) + 4 smaller notes.

| Rule | Check | Result |
|---|---|---|
| r1 有意图的设计 | foreground interest, depth, layering, color→emotion | **PASS.** Composition is a designed system, not a transcription of the fragments: 三段式竖幅 (下段院门残骸/中段人的层级/上段绿眼阵+窗纸暖点, l2-output-ch8.yaml:166), one master axis 院门→正房 governing all staging/camera/escape lines (:167), color as crisis meter — 窗纸暖点被她的身量逐跳吃掉，画幅即危机表 (:168). The gate wreckage line is carried from L1 dressing_intent as the全场景前景兴趣点 (B1 blocking :28). |
| r2 coverage 有推理 + 新地点交代 + 策略变化 | every group has `why`; variation | **PASS.** 17/17 groups carry a concrete why (期望观众效果). B1 is the location-establishing strategy (大远景钉死院落纵深与危险入口, :82–84). Move inventory: 急仰半拍(B1)→极缓推半档(B2)→越肩+同框快切(B3)→四段拆镜(B4)→固定大远景(B6)→后撤跟拍(B7)→竖向摇镜+俯瞰收幅(B8)→贴地横移跟拍(B9)→固定大全景(B11)→手持微晃(B14)→反打固定(B15)→侧面全景一镜(B16)→肩后低角度(B18)→横移+过肩焦点转移(B21)→缓推(B22)→快切加密(B23)→极缓推(B26). 缓推 appears 3× (B2/B22/B26) with three distinct intents (读不全的恐惧 / 目击附体 / 章末数步) — no generic-move spam. |
| r3 调度是工具 | occlusion, reveals, background dynamics | **PASS-with-notes.** Background dynamics are exemplary: 兽群作为移动的墙体入画，院地视线高度仍空 (B8 :42), 她的身位被兽群堆成一座扭动的塔 (B10 :46), 背景动态反转：兽群自她身上剥落 (B11 :48), 缠斗线往复拉锯 (B23 :72), rooster spread as a moving warm band (B24 :74). Note: composition promises 借树干半掩半露做人物揭示 (:167) but no beat executes a trunk occlusion — the elm appears only as scenery (B1 :28, B13 :52). The 尸鬼's ruined face is hidden/revealed through the LIGHT doctrine instead (see B2), which works, but the one declared 身位遮挡 device is uncashed. |
| r4 手艺具体性 | no dead tokens | **PASS.** Zero 「电影级布光/细腻质感」-class tokens; every choice is 光源/镜别/运动→观众效果. Even the abstentions are reasoned: 不做白汽（夜冷程度未在原文钉死） (:22). |
| r5 创作自由杠杆 | rotate unpinned visuals to max | **PASS.** The green-vs-warm chromatic war (台账四 vs 台账二/三, B23 双色角力 :15), the extinguishing of dying beasts' eyes (:12), the light-eating 尸气 (:24) — all free variables spun into thematic design rather than defaults. |
| r6 反对冲 | marks only with real edit-room reasons | **PASS-with-notes.** All 14 marks carry specific reasons; several are genuinely smart (M6 :197–201 gives the white mane an identity tag frame explicitly serving BL2 跨章认亲; M1/M10/M13 are light-change pin frames making ledger events independently cuttable; M7 is the causal pre-shot for B14's nausea; M9 makes the knife her POV surrogate). No "just in case" pairs. One near-miss: M5 (:194–196) offers an 俯瞰 alt of the very frame B8's main strategy already delivers as its 收幅 (:112 收幅切高角度俯瞰远景) — its reason (不依赖摇镜节奏) differentiates it, ruled acceptable, but it is the closest thing to hedging in the file. |
| r7 层纪律 | no dialogue rewrite, no beat invent/delete, no prop-ledger touch, no script repetition | **PASS.** Output quotes no dialogue (references only: 整段劝喻说出口 B4 :34, 心里那句咒骂走画面不出声 B14 :54 — correctly treating L1 B14's inner line as non-dialogue); all 26 beats present, none added; the L2's prop additions are staging uses of L1-pinned objects (blood stain on bricks B12 :50 follows L1 B12 verbatim 滴在院砖上洇开). Set addition 厢房 flagged under B3. |
| **r8 光源台账** | ledger pinned; changes motivated; geometry self-consistent | **PASS-with-notes — the strongest single piece of the run.** Ledger pinned in the first lighting block: 台账一 冷月（院门后上方，青白冷光，轮廓光） / 台账二 正房窗纸油灯（暖橙，常亮人间暖点） / 台账三 烟锅锅头（暗红火星常燃低强度点光） / 台账四 妖狐绿眼（自B8起，第二重光源） (:5–8). Every subsequent change is motivated IN-beat and traced: B1 ember dim (剧本钉死 :10); **fox-eye wash arrives WITH the horde** — 幽绿光自墙头屋脊向下漫 only from B8 (:11), never earlier; B11–13 dying beasts' eyes extinguish on visible death/scatter (:12); B15 explicitly reasons 灯未变，变的是受光者的位置 (:13) — the DP distinguishes receiver motion from source change; B19 ember brightens on the visible inhale (:14); B23 fire bursts on strikes (:15); B24 warm band on the door-open event (:16). Geometry doctrine applies the rule's own principle: 月亮在院门后上方…不照其正脸 (:17). Notes: (a) **pre-B8 face gap** — B4's 惨白双眼死盯的特写 (:97) and B5's 近景拍尸鬼脸皮抽动 (:101) precede the only fill the ledger allows her face (绿眼漫反光, :17), so these two units have no readable source under the file's own doctrine (see finding 3); (b) ember base state 暗红火星常燃 (:7) silently arbitrates an L1-internal contradiction — wardrobe 锅头烧得通红 (l1-output-ch8.yaml:13) vs B1 火星猛地一暗 (:39) — in favor of B1, building a motivated arc to 通红 at B19; good craft, unnoted seam arbitration (finding 5); (c) post-B19 ember level and post-B24 warm-band persistence through B25–B26 rely on the 常亮默认 without a clause. |
| **r9 上游钉死** | frozen L1: talking beats staged, possession through host, no reorder | **PASS-with-notes.** Mechanical: zero 沉默/未开口/谁都没先开口 in blocking or camera (grep clean). All 7 dialogue beats staged as speech (B3 :32, B4 :34, B5 :36, B7 :40, B10 :46, B20 :66, B22 :70). **Possession B20+ staged through 刘婆子's body exactly per script**: B22 她的身体即发声体 (:70), B23 佝偻身形挺拔几分（体态变化，站位仍自院心起） (:72) — no overlay/ghost-entity invention; the pre-possession tell (B21 幽绿寒芒) and wardrobe-pinned 衣着不变 both respected. No beat reordering B1→B26. **One violation — B21 (:68)**: L1 pins the look-back MID-RUN (爷爷…咬牙转身奔向屋门；回头一刹那他脚步一顿, l1-output-ch8.yaml:211); the L2 re-times it to AFTER 拉门闪身入内, and writes the entry twice (拉门闪身入内（门扇开合一次）…他记下这一眼，闪身进屋) against a single declared door cycle. Micro-reorder + duplicated entry (finding 2). |
| r10 物理可行 | premises, paths, hand logic | **PASS-with-notes.** All major action paths check out (B16 爷爷 mid-yard→door-step strike declared as 新位置; B19 刘婆子 院心→门前侧翼 dash declared :64; B24 roosters down the steps with a declared 动线 :74; B18 sidestep with clearance 尸气团擦他肩侧掠过 :62). The B21 double-entry muddle is the one physical confusion (counted under finding 2). M14's 尸鬼自上角压入 is geometrically defensible (her leap apex crosses the top of a low gate-side frame). |
| **r11 跨拍增量** | increments only | **PASS.** B1 legitimately sets the 初始盘面; every later entry writes only deltas with explicit non-change markers (二人位置不动 B2/B8, 无位移 B3, 原地不动 B5/B7, 对峙位不动 B14), declared 新位置/新入画 for every move or entrance (B6 新位置：院心偏院门一侧; B9 入画点：东墙头; B15 新位置：正房门前; B19 新位置：正房门前侧翼; B24 新入画实体：鸡群; B26 新入画：立于门洞残骸之间). One borderline anchor: B10 在原位（爷爷侧前半步） (:46) re-states the B4 formation — a reference anchor, not a re-statement of action; ruled acceptable. |
| **r12 跨字段口径** | blocking is geometry master | **PASS-with-notes — one hard contradiction.** atmosphere and coverage_marks sync to blocking everywhere checked (B6 dust :20 vs :38; B13 roll dust; B23 fire vs :72; M4/M7/M8/M11/M13 all re-derive from blocking facts). **FAIL-point: B15 (:132)** — camera says 机位设正房门前向院门方向反打 while describing a frame only a yard-side camera can hold (窗纸暖光在画幅上段…她的身量遮去半扇窗光 requires the window BEHIND her, i.e., camera on the yard side); blocking (:56) and lighting 台账二 both pin 窗纸暖光自她身后映亮狰狞轮廓. The direction label contradicts the blocking master AND the entry's own frame contents (finding 1). |
| **r13 覆盖承接** | every performance point / causal action covered | **PASS-with-notes.** Causal actions all get readable sizes (B16 全景一镜保住劈砍因果 + M8; B19 侧面中景; B20 中近景; B24 门洞特写 M13 + 低角度). Performance points covered: B3 冷颤+手 (main + M2), B4 listener (M3), B9 identity (M6), B14 nausea (main + M7 pre-shot), B17 fear (main + M9), B21 green eyes (over-shoulder + M11), B23 fire (M12), B25 剧颤 (近景). **One miss: B11 (:48)** — the L2 itself flags 刘婆子脸上的激动骤然变色、笑意垮下（面部表演点）, but the B11–13 camera group is 大全景固定 (兽群抛物线) + B12 近景撕半 + B13 低机位滚兽 — no shot reads her face, and no mark covers it (finding 4). |
| **r14 节拍可拆镜** | split points for long dialogue | **PASS.** The two longest dialogue beats get explicit in-group split sequences: B4 (:97) — 起句低角度中近景 → 中段侧面中景 → 中腰插尸鬼惨白双眼死盯的特写 → 收句正面近景 (four units, one per 语势), plus M3 listener full-figure; B20 (:147) — 烟锅甩敲中近景 → 边抡锅缠斗边回头喊话中景（台词骑在缠斗动作上）. Short lines ride single motivated units (B3 :92 three-unit cut; B22 :152 push carrying one sentence). No dialogue beat is left to die in a single flat size. |
| r15 绝对词 | no unverified absolutes | **PASS — exemplary.** Zero hits for 唯一/每条/全场最/全章第一/第一次/头一回. Preferred hedges used: 本场常亮的人间暖源 (:6), 常燃低强度点光 (:7). L1's 头一回掠过一丝恐惧 (B17) is deliberately softened to 此前未见的惧意 (:60). |
| r16 场内时钟 | continuous night, no silent time-skip | **PASS.** Explicit declaration: 本场自破门至父亲现身一贯连续实时，无时间省略，光线无需位移交代时移 (:25). All 突然/骤然 instances are event beats, not time compression; the B21→B24 off-screen interval (爷爷 inside fetching roosters) stays plausible in continuous time; B22's 缠斗暂缓半拍 (:70) is beat pacing, not a time jump. |

---

## B2 — Craft quality: is this a real DP's work?

**Verdict: PASS** — this reads as an authored shot plan, not template output. Findings below are refinements, not failures.

### 竖幅 9:16 thinking — pervasive and specific, not lip service
A distinct vertical device per set piece, and a stated vertical MOTIF doctrine (高度压迫是本场景的竖幅母题, :169):
- **B1 gate explosion** (:82): ground-level 大远景 with 画框纵轴吃满门洞与残墙的高度, boards fly into the upper frame 越二人头顶, camera tilts up WITH the boards then settles — height jeopardy puts the viewer under the crash.
- **B3** (:92): 尸鬼悬在画面上段、两位老人的后脑与肩占下段 — the shout physically drops from the top of the frame onto the elders.
- **B6** (:102): the zombie jump measured in the tall frame — 直体抛物线 is named as the 僵尸感的关键帧.
- **B8 horde** (:112): the signature move — a vertical tilt from ground level up the east wall to the ridge, 绿眼沿竖轴层层亮起 (the audience is surrounded bottom-to-top), resolving to a high 俯瞰 map frame; the horde is shot as 灯光事件而非一群动物.
- **B15** (:132–134): her leaps eating the upper-frame warm light — 再一跳就完了 read purely in frame economics (why-line is one of the best in the file).
- **B24** (:157): rooster necks 顶满画幅上段仰拍.
- **B26** (:162): 一动一静两个身形在同一竖轴上相向逼近 — the button frame as a vertical countdown.

### Blocking-as-revelation
- The 尸鬼's ruined face is governed as an INFORMATION curve via light: B2 silhouette (恐惧来自读不全, :89) → B4 white-eye insert → B17 the first readable emotion arrives lit by the ENEMY's wash (绿眼漫反光 on 鼻翼翕动/惧意, :137) — her first human flicker is delivered in fox-light, which is thematically exact for this scene (仙家 vs 邪祟).
- One genuine 身位遮挡 device is declared (elm trunk, :167) but never executed in any beat — the only craft promise the file does not cash.

### Camera moves with intent
Every move answers 为什么是这个运动: B7 后撤跟拍 = 摄影机替观众后退半步、又被老人的血勇顶回来 (:109); B8 tilt = 把涌入拍成灯光事件 (:114); B14 handheld 微晃 refusing the face = 跟着干呕比看清表情更生理 (:130); B22 push = 摄影机随一声宣号缓缓抬起，观众目击附体发生在身体上 (:154). 缓推 ×3 with three different dramaturgies. No generic move spam.

### Coverage marks — genuine edit-room thinking (r6)
The marks are not safety nets; they are cut-strategy: M1/M10/M13 pin ledger light events as independently cuttable frames (an edit-room literate use of inserts — light changes become editable facts); M6 weaponizes BL2's cross-chapter identity proposal into a cuttable 认领帧; M7 pre-loads B14's nausea causally; M9 turns the knife into her POV surrogate; M14 frames the chapter button as a genuine two-geometry choice (压迫感来源) with the decision explicitly left downstream. 14 marks / 26 beats is a disciplined density.

---

## B3 — Fidelity vs L1 + fragments + corpus

**Verdict: PASS.** 12 beats spot-checked line-by-line (B1–B2, B4–B6, B9–B12, B15–B17, B19–B21, B24–B26); the three prompt-named checkpoints all hold.

| Beat | L1/corpus fact | L2 staging | Ruling |
|---|---|---|---|
| B16 大砍刀 rebound | 头颅坚如磐石，钢刀应声弹回，震得他双手发麻；尸鬼连退好几步 (L1 B16; corpus:51–53) | 侧面全景一镜读完抢步→抡刀→刀落→弹回 + M8 虎口/刀身嗡震特写 + 尸鬼退向留在同帧深处 (:136–139) | **PASS** — rebound kept as main design, causality readable, tactile info delegated to the insert exactly where the wide cannot carry it. Note: the L1's earlier 刃口卷了一线 leak (wired-audit A2d, since fixed out of the L1) is NOT reintroduced by the L2. |
| B21–B25 rooster counter | B21 dispatch → B24 door-burst + 群像啼鸣 → B25 剧颤/逃 (L1 B20–B25; corpus:65–81; BL3: group handling, no names) | Chain fully staged; B24 keeps 几只 (no count, no names, no individual identity — exactly BL3's group convention); 门砰地自内推开 motivated as the warm-band light event; B25 近景剧颤 → 大远景连跳缩小 | **PASS** — with the B21 re-timing defect (finding 2) inside it. |
| B20+ 柳仙 possession voice | cast [刘婆子, 柳仙], speaker 柳仙, 声线转年轻姑娘腔，衣着不变 (L1 B22–B23; wardrobe note) | B22 她的身体即发声体 (:70); B23 佝偻身形挺拔几分（体态变化） (:72); no separate entity, no overlay; pre-tell at B21 via two green points + M11 | **PASS** — textbook host-body staging. |
| B4 parley | 抢前半步/身子绷直/烟锅横在身侧/尸鬼死盯 (L1 B4; corpus:13) | :34 exact + 越过爷爷半肩 geometry commitment; four-unit split + M3 | PASS |
| B6 first jump | 一跳四五米/咚闷响/浮尘微起 (L1; corpus:17) | :38 exact (残骸线与长凳之间 landing zone) + M4 dust insert | PASS |
| B9 leader charge | 翻墙/弓背贴地/疾窜如箭/直扑 (L1; corpus:31) | :44 exact + 东墙头 entry point + M6 | PASS |
| B12 tearing | 扯双腿撕两半/吞吃/血滴砖面洇开 (L1; corpus:41) | :50 exact (血渍 declared as ground-state increment) | PASS |
| B15 door approach | 挂兽连跳五六米/逼近屋门/窗纸暖光映轮廓 (L1; corpus:49) | :56 exact (台阶下 is an added architectural specific) — camera entry defective (finding 1) | PASS-blocking / camera flagged |
| B17 blade fear | 死盯刀/鼻翼翕动两下/嗅血气/惧意 (L1; corpus:55) | :60 exact, 头一回 softened to 此前未见 | PASS |
| B19 smoke counter | 抽烟锅/通红/深吸喷烟/正撞尸气/化解 (L1; corpus:61) | :64 exact + 两团气体半空相遇 geometry + M10 | PASS |
| B24 door burst | 门砰推开/几只火红大公鸡/昂首齐鸣 (L1; corpus:77–79) | :74 exact, group-only per BL3 | PASS |
| B26 father | 残骸之间/循动静/僵立夺路正前方/相对 (L1; corpus:83) | :78 exact (一动一静、同轴相对) + M14 | PASS |

**Invented geometry/props/light inventory** (none contradict upstream; listed for provenance):
1. **厢房** (blocking B8 :42; lighting 台账四 :8) — a side-wing building absent from L1's set canon (dressing_intent lists 院墙/石磨/柴垛/正房; L1 B8 says only 屋顶). Load-bearing for the green-eye layer's distribution. Should be ratified in the scene card or dropped (finding 6).
2. Benign staging commitments: 东墙头 entry (B9), 院心偏南 compass (B9/B12/B15 — a compass is never pinned once; 院门=南 must be inferred), 台阶下 (B15), 滚至老榆树根附近 (B13), 越二人头顶高度 (B1), 门洞两米余 (composition), 兽群减半 (B11, a soft invented fraction).
3. Motivated light-behavior additions within DP remit: dying beasts' eyes extinguish (:12), ember brighten-on-inhale (:14), 尸气 as light-devouring body + 白烟自内透亮 (:24) — all r8-compliant (visible in-beat motivation), all physical extrapolations of L1-pinned facts (绿眼如鬼火 / 烧得通红 / 黑色尸气).
4. Wardrobe/prop usage stays inside L1 pins: 红布条 arcs (B7/B16/atmosphere :23), 寿衣暗紫底金竹纹缎面在绿光下残存湿泽 (:23), 几只 roosters with no count inflation (BL3's 三只 proposal NOT prematurely committed).

No invented dialogue, no invented beats, no reordered beats (except the B21 intra-beat micro-timing), no prop-ledger contradictions found.

---

## B4 — Verdict and refinements

### Final verdict: **L2-VALID** — the stage works; iterate.

26/26 beats blocked with increment discipline, a motivated 4-source light ledger that survives a beat-by-beat motivation trace, 17 camera groups with real intent and no move-spam, 14 disciplined marks, exemplary r14/r15/r16 handling, and host-body possession staging. The defects are local and mechanically fixable — none invalidates the layer's architecture or requires re-running L1. Roll-up: **B1 PASS-with-notes · B2 PASS · B3 PASS · overall L2-VALID.**

### Findings (house severity: P2 = would mislead downstream shot layer; P3 = polish)

1. **P2 · r12 · B15 camera (:132)** — 机位设正房门前向院门方向反打 contradicts both the blocking master (:56: window light behind her ⇒ camera on yard side) and the entry's own frame contents (窗纸暖光在画幅上段…遮去半扇窗光). The why-line (她一跳一跳吃掉画面与暖光) already describes the correct shot. **Fix:** relabel to 自院心低机位向正房方向 (one line), keep everything else.
2. **P2 · r9/r10 · B21 blocking (:68, camera :147)** — look-back re-timed from mid-run (L1: 转身奔向屋门；回头一刹那他脚步一顿) to after 拉门闪身入内, and the entry is written twice (拉门闪身入内…闪身进屋) against one declared door cycle (门扇开合一次). **Fix:** single entry pass, look-back stated once (mid-run or at threshold — pick one), camera B21 re-synced.
3. **P3 · r8/r12 · B4 (:97) / B5 (:101)** — 尸鬼 face units (白眼特写, 脸皮抽动近景) predate the only face fill the ledger allows (绿眼漫反光, from B8). **Fix:** add a motivated micro-source (a moon sliver through the B1-smashed gate striking brow/jaw — the broken door opens a new light path, itself B1-motivated) or re-frame both units as rim-lit profile/eye-sliver reads.
4. **P3 · r13 · B11 (:48)** — the self-flagged 面部表演点 (激动骤然变色) has no main shot (group is 大全景固定) and no mark. **Fix:** add a 近景变色 mark or a cutaway unit in the B11–13 group.
5. **P3 · seam · ember base (:7 vs L1 wardrobe :13)** — the L2 silently arbitrated an L1-internal contradiction (wardrobe 锅头烧得通红 vs B1 火星一暗) in favor of B1, building 暗红→通红@B19. Good craft; the arbitration should be visible. **Fix:** L1 wardrobe line re-worded (锅头暗红火星常燃，B19拍烧至通红), or an L2-side note field for upstream arbitrations.
6. **P3 · set canon · 厢房 (:8, :42)** — ratify in the L0.5 scene card / L1 dressing or reduce to 院墙+正房屋脊.
7. **P3 · craft · composition :167** — cash the 老榆树半掩半露 occlusion promise in a beat (e.g., the B20–B23 缠斗线 crossing behind the trunk, or B15's approach revealed past it) or cut the sentence.
8. **P3 · r6 · M5 (:194)** — differentiate harder from B8's own 收幅俯瞰 (different height/axis) or drop.
9. **P4 · polish** — (a) pin the compass once in B1's 初始盘面 (院门=南) instead of implying it; (b) one clause each for post-B19 ember level and post-B24 warm-band persistence through B25–B26; (c) B10's 原位（爷爷侧前半步） anchor is borderline r11 — acceptable, keep it to position anchors only.

### What must change before L2 runs on more chapters

- **Apply findings 1–2 (the P2s) and add a self-check to the L2 pass**: before writing each camera entry, re-derive its frame contents from the blocking master's geometry (this is the same recurring P2 class as e20's 机位/落幅几何 findings — the house's most frequent L2 defect; a checklist line is cheaper than an audit round).
- **Add an r13 walk to the L2 pass**: after camera_strategy is written, walk every blocking-flagged 表演点 and confirm main-or-mark coverage (B11-class misses are cheap to catch).
- **Set-canon discipline**: environment additions (厢房) must be either upstream-ratified or written as staging options; pin the compass once per scene.
- **Fix the L1 wardrobe ember line (finding 5)** so the L1→L2 seam never needs silent arbitration.

### L1→L2 seam needs

1. **Ship a distilled 视觉参考方向 block in the L2 brief.** Evidence it matters: this L2, blind to the board, re-derived its grammar through the L1 fingerprints — dead-white non-emissive 尸鬼 eyes vs emissive fox eyes (board G4's avoid-list, exactly), ground-level 被围观感 camera (G5's 脚踝高度 doctrine), possession green restraint with no full-face wash (G3's rule), 油灯暖点/青蓝 dual system (G6). The convergence is impressive but also luck-dependent: the 尸气 look diverged silently (L2: light-devouring black body :24 vs board G4: 暗青黑薄烟、低浓度贴地流动). Distill the board to per-scene lighting/composition grammar lines — and TRANSLATE, don't paste (the board's live-photo texture notes — 80年代负片颗粒/纪实老照片 — clash with the brief's 3D国漫动画CG style line; the seam needs the grammar, not the film-stock nostalgia).
2. **Populate the 前后章/scene-state line** — the L2 brief's 前后章 block is empty (same gap as the L1 brief). Consequence here: B26's gate button frame stages 父亲 alone, but the 大黑狗 is stationed at the gate as of ch7:65/ch9:1 (the same seam the L1 audit flagged) — a DP composing the chapter's final frame needs the set-state to decide.
3. **Keep the beat_ledger riding inside the L1 YAML — make it explicit convention.** It worked: BL2→M6 identity frame, BL3→group-only roosters. Downstream should know the ledger rows are binding L2 material, not L1 housekeeping.
4. **Brief hygiene:** the output-format example carries a stale `scene_id: C7S1` from another chapter (executor handled correctly); the 风格 line (3D国漫CG, 竖幅 9:16) should sit next to the distilled reference grammar so the two never drift.

**Bottom line:** the L2 stage demonstrably works on a hard chapter (single-location night battle, possession mechanics, group entities, four interacting light sources) — VALIDATE-AND-ITERATE, with two P2 line-fixes and the seam wiring above before the layer runs across the book.

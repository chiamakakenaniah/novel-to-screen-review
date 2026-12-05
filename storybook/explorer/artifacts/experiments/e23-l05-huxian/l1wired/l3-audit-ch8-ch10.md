# L3 Shot-Layer Audit — e23 ch8 + ch10 (FIRST-EVER L3 run: allocator / shot-definition, post-validate-l3 adversarial pass)

**Auditor:** fresh-eyes adversarial audit agent (no prior context; everything derived from files).
**Scope:** the first two L3 outputs of the workstream — ch8 (battle night: 1 scene C8S1, 26 beats B1–B26 → 51 shots) and ch10 (epilogue: 7 scenes C10S1–S7, 42 beats → 94 shots). Both already passed the mechanical validate-l3 (verbatim joins, covers, roster names, slug); this audit hunts everything the machine CANNOT see: (a) dp materialization fidelity against the L2 camera_strategy (under-materialization AND over-invention — ch8's zero-violation L2 must survive into dp), (b) alt_refs accounting incl. content-hold (can the referenced shot actually carry the mark's stated frame?), (c) covers sanity (contiguity / orphans / mega-shots / dialogue re-join), (d) prop_state chains (麻绳·大砍刀·烟锅·兽尸挂件·寿衣·白布条·驴车 class) against the L2-pinned wardrobe/prop account, (e) purpose/establish discipline, (f) action prose (concrete, no invention, no lens language), (g) ch8末镜台账 vs ch10 opening states (ch9 L3 does not exist — ch9-dependent gaps recorded as KNOWN), (h) duration/pacing flags.
**Files audited** (base = `experiments/e23-l05-huxian/`):
- Under audit: `l1wired/l3-output-ch8.ndjson` (3 lines: meta / C8S1×51 / ledger), `l1wired/l3-output-ch10.ndjson` (9 lines: meta / 7 scenes 18+3+24+14+18+13+4=94 / ledger)
- Briefs: `l1wired/l3-prompt-ch8.txt`, `l1wired/l3-prompt-ch10.txt` (L3_RULES 1–14 + output format; embed the frozen L1 + L2)
- Authority: `l1wired/l1-output-ch8.yaml`, `l1-output-ch10.yaml` (script), `l1wired/l2-output-ch8.yaml` (the zero-violation battle L2), `l2-output-ch10.yaml` (audit-clean)
- Precedent + rubric: `l1wired/l2-audit-ch8v2.md` (house structure; P2 = would mislead downstream, P3 = polish)
- Ground truth: `corpus/ch7.txt`–`ch10.txt`
**Method:** full read of both outputs shot-by-shot; independent re-derivation of dp {size,angle,movement,lens,composition} for **all 51 ch8 and all 94 ch10 shots** against the camera_strategy text (machine position → facing → frame edges → whose face that axis reads); mechanical re-verification via `/home/z/my-project/scripts/l3_audit_checks.py` (dialogue/vo fragment joins re-checked verbatim against L1 — all equal; characters-vs-cast-union; covers contiguity/order/orphan/mega; alt_refs accounting; filler; enums; action lens-language lint; location rule); corpus spot-checks on corrected lines (让你/扛/地排车 all carry L1's documented fixes; 老婆子我只能替天行道, 一敲离魂/二敲走魄/三敲了冤孽, 三山皆有主 verbatim in source).

**B0 structural pre-check: PASS both.** NDJSON line roles correct (meta / scenes / `{"beat_ledger":[]}`); shot_ids `C{ch}S{n}-{nn}` sequential with no gaps; `shots[].location` == scene location everywhere; dp.size ∈ 7-value enum and purpose ∈ 5-value enum everywhere; no code fences; full-quote ASCII hygiene (dialogue quotes are 全角). My re-verification reproduces the mechanical pass on joins/marks/roster-names — the findings below are all above that validator's line of sight.

---

## B1 — Rule compliance (L3_RULES 1–14, l3-prompt-ch8.txt:6–21 / l3-prompt-ch10.txt:6–20)

| Rule | ch8 (C8S1, 51 shots) | ch10 (C10S1–S7, 94 shots) |
|---|---|---|
| r1 location=scene | **PASS** | **PASS** |
| r2/r3 verbatim dialogue/vo (+split license at 气口) | **PASS** — B4's 110-char line split into 3 fragments (C8S1-05/06/07, each ends at a comma; join == L1 byte-for-byte); 7 dialogue lines, 0 vo, all verbatim | **PASS** — 5 split lines (C10S3-16/17/19 B9; C10S4-02/03/04 B2; C10S4-11/12/13 B6; C10S6-05/06/07 B4; C10S3-05/08 B3-vo) all join-equal, splits at commas; 19 dialogue + 5 vo lines all verbatim; L1's documented corpus corrections (让你尽快/如果扛不过去/地排车) carried, corpus-confirmed |
| r4 characters ⊆ covers' cast-union | **BREACH-LITE (P2, finding 1)** — C8S1-46 `['爷爷']` ⊄ B24 cast ∅ (the one hard breach the mechanical pass let through — its roster check is name-only); inverse case C8S1-21 (`[]` over a 爷爷-frame) | **PASS-LITE** — no hard breach; one inverse case C10S6-13 (爷爷's 牵驴背影 in frame, not in characters) — same class as ch8 finding 1 |
| r5 prop_state chains | **PASS with P3** (finding 4: 大砍刀 ledger drop after -39; thin 末镜台账) | **2 P2** (findings 2–3: 烟锅 un-lights itself in S6; 大黑狗 dropped in S5) + P3 (麻绳) |
| r6 establish first-of-location | **PASS** — C8S1-01 establish/WS | **PASS** — S1-01 / S2-01 / S6-01 all establish/WS; S3/S5/S7 (re-visits) also re-establish at WS — good practice |
| r7 dp materializes strategy; no lens terms in action | **dp PASS (exemplary)** — 51/51 trace to strategy text, zero geometry contradictions; action lens-ban: 1 P3 (finding 5) | **dp PASS** — 94/94 trace, zero geometry contradictions; action lens-ban: **P2** (finding 4: 16 shots) |
| r8 action density vs duration | **PASS** | **2 P3 flags** (finding 5) |
| r9 台账承接 (prev-chapter handoff) | 末镜台账 thin (finding 4) — the ch9 handoff artifact under-carries | **PASS** — opening states (C10S1-01: knife 脱爪没进墙根碎影/烟锅余烬暗红/柳仙已退) all consistent with ch8末 through the ch9 pins; KNOWN gaps listed in B2 |
| r10 covers declaration | **PASS with P3** (finding 3: B7 and B25 runs non-contiguous — pull-in device) | **PASS** — every beat covered, contiguous, ordered; no mega-shots |
| r11 alt_refs | **PASS** — 11/11 marks realized once, no phantoms; the 1 alt_take (M7) realized as a standalone shot (C8S1-37, correct alt geometry) | **PASS accounting, FAIL content** — 21/21 realized, no phantoms, but 3 of the chapter's 4 alt_takes referenced onto shots that hold the 正拍 geometry (P2, finding 1) |
| r12 filler AND | **PASS** (all false == all beats non-filler) | **PASS** |
| r13 检索自主权 | **PASS** — ch7/ch9 references resolved, never invented (承ch7守门放狗 at -50; BL3's 三只大公鸡 group treatment honored at -46/-47) | **PASS** — ch9 pins resolved correctly (knife correctly absent from S2/S4 per 台账"下落未叙、不得上画面"; dog's death sourced to ch9 缠斗线; one mild over-invention at C10S6-09, finding 7) |
| r14 ledger empty / no invention | **PASS** — `beat_ledger:[]`, zero invented lines/characters/beats (mechanically re-verified) | **PASS** — same |

**B1 verdict: ch8 PASS-with-2-P2 · ch10 PASS-with-3-P2.** The allocator's core discipline — verbatim carry and beat allocation — is clean in both; the defects live exactly where the machine can't look: frame-vs-roster semantics, alt_take geometry, prop-ledger regressions, and action register.

---

## B2 — Fidelity + chains (the allocator's core risk)

### (a) dp materialization fidelity — independent re-derivation (sample; all 145 shots re-derived, zero geometry contradictions in either chapter)

ch8 (battle night — the L2's zero-violation status SURVIVES into dp at every sampled site):

| shot | strategy says | dp says | verdict |
|---|---|---|---|
| C8S1-01 | 院内西北角榆树干与西墙夹角暗部贴地低机位朝南；下缘=空凳面/上缘=冷月与破口/左=东墙/右=柴垛 | WS·same corner·24mm广角·固定；comp carries all four edges + 背影只得轮廓光边 | **faithful** (establish) |
| C8S1-03/04 | B2 北端长凳一线低机位朝南剪影 + B3 两人以南光路空当朝北反打双人中近景 | MLS·月光进路北端朝南 / MS·以南空当朝北反打（爷爷左·刘婆子右） | **faithful** (reverse pair geometry exact) |
| C8S1-05–08 | B4 三步拆镜：东侧两步过肩双人→光路中段朝北近景缓推半档→肩后朝南缓推（听者帧） | MLS过肩 / MCU缓推半档 / MCU缓推续近 / MS肩后85mm缓推，尸鬼白眼听者帧落 -08（无台词，正确） | **faithful + legitimate extra split**（把第二步的推近拆成 -06/-07 两镜装下中后段台词，几何未发明） |
| C8S1-12 | B6 东墙石磨一侧贴地朝西横摇跟跳，落地闷响镜头一颤 | WS·同位·横摇跟跳（落地闷响带一瞬震颤）·24mm | **faithful** |
| C8S1-15/16 | B8 南段贴地朝北大远景仰拍满脊绿眼 + 同位推近越肩收两老中景 | EWS·仰拍·16mm / MS·推近，冷正面光叠绿漫反光 | **faithful** |
| C8S1-19 (M9) | 后脊白毛斜切光路被冷光擦亮的贴地特写 | CU·贴地侧望脊线·100mm，白毛擦亮一线 | **faithful** |
| C8S1-23/24 | B11 石磨一侧半高朝西横摇跟甩 + 刘婆子朝北近景缓推喜褪煞白 | WS·横摇跟甩 / MCU·缓推 | **faithful** |
| C8S1-29 (B15 climax) | 堂屋门口台阶东缘朝南"家的视点"纵深帧，窗光自机器身后越过镜头托出她朝北的脸 | WS·台阶东缘朝南·28mm，comp 逐缘照抄 | **faithful** |
| C8S1-30/31/32 | B16 台阶东缘朝南近低角（劈落在近框边缘）→门缝内侧借位越肩→俯拍刀身卷痕特写 | MCU 28mm·近低角 / MS·借位越肩 / ECU·俯拍100mm微距 | **faithful** (3-step split exact) |
| C8S1-33/34 (M5) | B17 尸鬼与堂屋门口之间朝南近景缓推（白眼恐惧） + M5 他与尸鬼之间朝北反打（他面南得窗光淡染） | CU·85mm·缓推 / CU·朝北反打 | **faithful** |
| C8S1-37 (M7) | 自刘婆子身后朝北的正机位备选（白烟柱离机而去纵深版） | MS·身后朝北·纵深版 comp | **faithful — alt realized as its own shot (the model practice)** |
| C8S1-40–42 | B21 东侧并行北移朝西偏北横移跟拍，顺视线向左外甩半拍落点后甩回 + M6 门缝光特写 | MS·横移跟拍（甩半拍·落点·甩回）+ ECU/MCU 门缝 | **faithful**（但 -42 的 action 反了开门方向，见 finding 2 — dp 本身无错） |
| C8S1-46/47 | B24 院心北缘朝北中景（亮窗在西·面北时西居左）+ 院心朝南大远景快收 | MS·35mm / EWS·16mm，东西绿眼线按面南方位 | **faithful** (compass glosses carried) |
| C8S1-50/51 (M8 + 末拍) | M8 父亲与尸鬼之间朝南正面近景 + B26 院心东侧朝南大远景定格（三组人钉回纵深轴） | CU·85mm / EWS·24mm·定格 | **faithful** |

Lens family is a consistent house set (16/24/28/35/50/85/100mm) filling only where the strategy is silent — invention of focal length, never of geometry. **No under-materialization (every strategy-specified position/facing/edge survives verbatim in dp.angle/dp.composition) and no over-invention (zero contradictions of the L2's zero-violation status).**

ch10 (epilogue — same verdict; sample):

| shot | strategy says | dp says | verdict |
|---|---|---|---|
| C10S1-01/02 | 院心偏北低机位朝北望正房（她面南挣起正对机器）+ 东侧横向低机位朝西跟拍跌撞侧影 | WS·24mm / MLS·28mm·横移跟拍 | **faithful** (establish) |
| C10S1-03/04/05 (M1) | B2 追逐线东侧低位朝西横拍（追·抡·落三点同线）+ 落点特写 + 东侧朝西收落定（额角钉靶） | MLS·28mm / CU·85mm / MLS | **faithful** |
| C10S1-06/07 (M5) | B3 尸身头侧正东低位朝西全景缓推半步 + 弓鞋踩定贴地特写 | WS·24mm·缓推半步 / CU·85mm | **faithful** |
| C10S1-08–13 | B4–B6 承东侧机位不动，同轴逐档收紧，三敲各迸一蓬弱一蓬 | MS→MCU→CU 同轴；13 三敲·MS；火星递弱全在 comp | **faithful**（十字骨架：杆垂直×尸横陈，交点即敲击） |
| C10S1-14/15 (M3) | B6 正上方垂直俯拍盖印帧 + 备选东侧低角版（垂落烟锅与不动的脸） | EWS·俯拍·24mm / MS·东侧低角·35mm | **faithful — alt again realized as its own shot** |
| C10S2-01–03 | 西门侧暗部贴炕沿下低位朝东北→房心西南朝东北炕头→房心朝西拍西门 | WS / MCU / MLS 三机位全落 | **faithful**（但 -03 的 alt_refs M1 不成立，见 finding 1） |
| C10S3-03 | B2 豁口内一线低机位朝北缓摇，摇轴不换向自东向西 | WS·24mm·缓摇·同句照抄 | **faithful** |
| C10S3-20/21 (M4) | B10 豁口内侧朝南（面北背月、正脸不进光路直射）+ 空绳特写 | MLS·35mm / ECU·100mm | **faithful** |
| C10S4-05/06/07 | B3 闪回两轴：房心南侧朝北图腾帧 + 炕沿南缘朝南跳窗帧 + 回暗角收束 | WS/MLS/WS，压暗半档记忆标记 | **faithful** |
| C10S5-01/02/03 (M1) | 院心朝南望豁口 + 尸身东南侧低位朝西北横拍装车 + 下摆贴地特写 | WS / MLS / ECU | **faithful** |
| C10S5-08–12 (M3) | B4 坟坑东侧朝西偏北坑口→收紧中景→回东南大远景收→院心朝东独立帧（东天只属朝东画幅） | MLS/MS/EWS/WS 四单元全落 | **faithful** |
| C10S6-01/02 | 土路中央低机位自驴车背后朝东北 + 路侧田埂朝西南迎面 | WS·背随跟拍 / WS·固定迎拍 | **faithful** (establish) |
| C10S6-05/06/07 (M1) | B4 前端板处朝西南迎面；"九岁"两字缓推半步同步落定 | MCU→CU·缓推半步 | **faithful** |
| C10S7-01–04 | 西门内贴墙朝东（一轴装下光的来处与睡的人）→向北低速缓推→垂直俯拍睫毛大特写 | WS / MCU·低速缓推 / ECU·100mm | **faithful** |

### (b) alt_refs accounting

- ch8: M1→C8S1-11, M2→-17, M3→-21, M4→-26, M5→-34, M6→-42, M7→-37, M8→-50, M9→-19, M10→-41, M11→-10 — **11/11 realized, each mark's stated content actually holdable by its shot** (刀/烟锅双近景 at -11 ✓, 白眼扫墙 at -17 ✓, 血珠洇砖 at -26 ✓, 白毛擦亮 at -19 ✓, 绿芒双眼 at -41 ✓…). No phantoms. **Clean.**
- ch10: 21/21 realized (S1 M1–M5→04/10/15/17/07; S2 M1→03; S3 M1–M4→04/06/18/21; S4 M1–M3→03/05/12; S5 M1–M4→03/07/10/13; S6 M1–M3→06/10/12; S7 M1→02), no phantoms, no beat-mismatches. **BUT 3 of the chapter's 4 alt_take marks are cited on shots that hold the 正拍 geometry — the mark's alternative frame exists nowhere in the file (finding 1).** The insert/coverage marks all hold their content.

### (c) covers sanity

- ch8: all 26 beats covered, order preserved, no orphans, no mega-shot spanning non-adjacent beats (the four 2-beat shots -03/-16/-17/-29/-51 all cover adjacent beats). **Two non-contiguous beat runs** (B7 at -13/-14/-16; B25 at -48/-49/-51 — both the "pull-in an adjacent beat to legalize on-frame cast" device, finding 3).
- ch10: all 42 beats covered, every run contiguous and ordered, zero orphans, zero mega-shots. **Clean — better than ch8 on this axis.**
- Dialogue re-join spot-checks (3 per chapter, against L1 and corpus): ch8 B4 = -05+06+07 (…专门收拾你的，| 人死不能复生…执迷不悟，| 老婆子我只能替天行道…地府投胎。 — join equal, corpus-confirmed); ch8 B3 = -03 single (你们害死了我… ✓); ch8 B20 = -39 ✓. ch10 S3-B9 = -16+-17+-19 (…成不了尸鬼，| 丢在后山…重新安葬，| 了结。); ch10 S4-B2 = -02+-03+-04 (…八条尾巴，| 跳出了窗子…晕过去了，| 怎么都喊不醒…); ch10 S6-B4 = -05+-06+-07 (…不是他死就是别人死。| 九岁…这条小命就没了，| 千万别让他出门。) — all join-equal, split points all at 气口. vo splits (S3-B3 across -05/-08 riding the three L2-sanctioned units; S5-B1/B3; S7-B1) also join-equal.

### (d) prop_state chains

- **麻绳**: ch8 -50 攥紧牵狗 → -51 绳头在手 ✓ (承ch7守门放狗) → ch10 S3 -20/-21/-22/-23/-24 挽腕随行 ✓ → **drops out of C10S5 while 父亲 hauls on screen (finding 6)**.
- **卷刃大砍刀**: ch8 -01 横提→…→-32 卷痕物证→-39 last ledger entry→**-40..-51 silent (finding 4)**; ch10 S1-01 correctly re-pins 脱爪没进墙根碎影、下落未叙 (ch9-转手 KNOWN), and S2/S4 correctly keep it off-screen per the ch10 wardrobe pin. The ch8→ch10 knife account is consistent *through* ch9's documented pins.
- **道具_大烟锅子**: ch8 峰值→炽红 held to -49 ✓; ch10 S1 余烬暗红→四蓬火星递弱→灰红 ✓ (台账逐拍兑现), S3 灰红不迸火星 pinned in every shot's ledger ✓, S4 拄着 ✓, S5 -13..-18 ✓ (resolved correctly over an L2 internal conflict, see B3), S6 -01..-08 未点火 ✓ → **-09 点火暗橙 → -11/-12/-13 "未点火" regression (finding 2)**.
- **兽尸挂件**: ch8 -23 死兽眼灭 → -48 随弹跳颠动 ✓; ch10 S1-01 双爪已空/散落墙根 (ch9 KNOWN) ✓ — the 咬死不松口=死兽 reading carried faithfully.
- **寿衣 (老三媳妇)**: ch8 暗紫金竹纹残泽 ✓; ch10 S1 湿泽一线 → S5 -02/-03 下摆最后一拖 (M1) ✓. **吴劫素白寿衣**: S2→S4→S7 白上叠白、油灯已熄的跳变链 ✓.
- **白布条**: S5 -13 取出→-14 缠中→-15 缠好自此起→-16..-18→S6 全场缠头 ✓ (wardrobe pin 延续到送医路上 honored).
- **驴车**: S5 -16 进院→-17 上车→-18 坐定→S6 行进 ✓ (BL1's 端点拍裁定 honored).
- **大黑狗**: ch8 -50/-51 抵腿低吼 ✓ → ch10 S3 -03/-04 伏尸血泊 ✓ → **C10S5 drops it (finding 3)**.

### (g) ch8 末镜台账 vs ch10 opening states

No contradiction anywhere: every divergence between C8S1-51's account and C10S1-01's states is explained by a documented ch9 pin (knife 攥住→脱爪; 烟锅 通红渐冷; 绿芒→附体已退+新疤一目; 大黑狗 低吼→剖腹伏尸; 麻绳 牵狗→空落挽腕; 残存绿眼→墙根零落暗绿; 挂件→双爪已空). **KNOWN ch9-dependent gaps (not defects, but ch9's L3 MUST pin them):**
1. **大公鸡群** — ch8末 散在院心暗处; ch10's L1/L2 are *silent about the chickens for the whole chapter* while S3/S5 walk the same yard at dawn. If ch9's L3 does not disperse them (鸡回笼/散出院外), ch10's dawn tableau has an unaccounted flock on screen. **The one seam item with no ch10-side authority either.**
2. 卷刃大砍刀 transfer chain (爷爷携入堂屋 → 尸鬼攥住 → 跳窗脱爪) — ch8's thin末镜台账 (finding 4) makes this harder than it should be.
3. 刘婆子's 额至嘴角新疤+一目盲 infliction (ch9 院外闷哼) and 大黑狗's death (ch9 缠斗线).
4. B25's "相距尚余一两跳，接ch9 B1最后一跳撞个正对" — the cliffhanger resolution.

### (h) duration/pacing flags — ch10 only (ch8 clean)

- **C10S4-10** carries B5's ~95-char judgment line whole in one 15s shot, while B2 (72 chars) and B6 (65) in the *same scene* were split into 3 fragments each — the longest line got the least pacing (finding 5).
- C10S6-04 (~70 chars, ~15–18s at drama pace) borderline unsplit — same class, milder.
- ch8's only long line (B4, 110 chars) was correctly split 3-ways; no flag.

---

## B3 — Process observations

1. **One conflict, three different resolutions.** "Strategy-mandated frame occupant vs L1 cast-union" hit three times and was answered three ways: C8S1-21 emptied `characters` over a 爷爷-frame, C8S1-46 filled `characters` over an empty-cast beat (hard r4 breach), C10S6-13 silently omitted 爷爷 from a frame he occupies. The layer needs one written policy — recommend: frame-honesty wins (declare the visible name) + `gap_note` the L1 cast gap upstream.
2. **alt_take doctrine is unsettled.** ch8 M7 and ch10 S1-M3 realize the alternative geometry as standalone shots; S2/S4/S5 tag the mark onto the 正拍 shot and the alt frame never exists. Rule 11's "你只做引用" covers the *reference*, not the *content-hold* — realize-as-shot is the only version stage-B can board without re-deriving from L2.
3. **Action register drift between chapters.** ch8 wrote all 51 actions in world-space (0 frame terms; e.g. -12 "她落定在长凳与刘婆子连线以南数步"); ch10 leaked 画幅-family language into 16 of 94 actions — the two outputs read as if written under different readings of r7. The ch8 standard is the house standard; carry it forward.
4. **gap_note is a dead channel (0/145 shots)** despite at least four real seams (findings 1, 3; the C10S5 台账 conflict below; the S7 M1 placement). The layer's only confession mechanism is unused — mandate it at every seam.
5. **L2 internal conflict, resolved correctly but silently:** C10S5 lighting 台账三 says 刘婆子 "屋内歇息…不入本场景画，锅头不置台账" until B6, but L1 B5 + L2 blocking B5 have her at the 正房门口 being bandaged with pipe in hand; L3 followed the blocking (right call) with no gap_note. Flag L2 for the wording fix.
6. **C10S7-02 (M1 light-frame insert) placement:** its reason wants it as the S6→S7 transition pad, but r6 (establish first) correctly outranked that — the L3's ordering is right; stage-B should be told the insert may be lifted ahead of the establish in the cut.
7. **Good allocator instincts worth keeping:** the extra split of B4's step-2 push (ch8 -06/-07) without inventing geometry; the strategy-verbatim carry of compass glosses (面北时西居左 / 南在左·北在右); BL3's group-treatment of the chickens; the corpus corrections carried without reintroducing source typos (让进/抗/地盘 all stayed corrected) — except the one inherited 巅 (finding 8).

---

## B4 — Verdict and findings

### ch8 — **L3-VALID (iterate)**: P1 0 · P2 2 · P3 4
### ch10 — **L3-NEEDS-FIX (edit-pass only — every fix is one line, no re-allocation, no beat re-mapping)**: P1 0 · P2 3 · P3 5

Severity per house rubric (P2 = would mislead downstream stage-B / continuity; P3 = polish). No P1 in either chapter: no fabricated dialogue, no broken verbatim join, no orphaned beat, no structural corruption.

**ch8 findings:**

1. **P2 · r4 / frame-vs-roster (two-headed).** C8S1-21 ships `characters: []` over a shot that is entirely 爷爷's back — M3: 「爷爷肩线松开半分的背影中近景（机器在他北侧朝南）」, and L2 B10 blocking keeps him on frame (「爷爷握刀未动、面南（听者反应：绷紧的肩松了半分）」) though L1 B10 cast `[妖狐眷属, 老三媳妇, 刘婆子]` omits him; meanwhile C8S1-46 ships `characters: ['爷爷']` over B24, whose cast is `[]` — a hard r4 breach (the only one the mechanical pass missed; its roster check validates names, not cast-union). Same conflict, opposite resolutions, 25 shots apart. **Fix:** adopt frame-honesty at both sites (add 爷爷 to -21 and keep him at -46) and `gap_note` the L1 B8/B10/B24 cast gaps; extend validate-l3 to check ⊆ cast-union.
2. **P2 · action contradicts blocking (door agent inverted).** C8S1-42: 「堂屋门被自内推开一息——一线暖黄的光自门缝里泻出来」 vs B21 blocking 「随即回身推门、侧身掩门而入」 — at B21 the door is opened by 爷爷 **from the yard** as he slips in; 「自内推开」 is B24's grammar (「正房屋门砰地自内推开（爷爷在屋内放鸡）」) pasted one beat early. Boarded literally, the insert animates a door swinging open from the wrong side with no one at it. **Fix:** 被自内推开一息→被爷爷自外推开一息（他侧身掩入、门随即掩拢）。
3. **P3 · r10 covers-adjacency.** B7's run is `-13/-14/-16` and B25's is `-48/-49/-51` — both interrupted by an intervening shot; both are pull-ins of a neighbouring beat to legalize on-frame cast (爷爷/刘婆子 at -16 per B8 blocking; 刘婆子's 近前景背影 at -51 per the B26 strategy), and -16's action carries no B7 content. **Fix:** patch L1 casts (B8 += 爷爷, 刘婆子; B26 += 刘婆子) and drop the stale covers — or keep and `gap_note`.
4. **P3 · r5 ledger drop + thin 末镜台账.** 宽背大砍刀 last appears at C8S1-39 (「爷爷闻声攥刀一顿」); -40..-51 are silent while 爷爷 carries it into the hall (wardrobe pins 双手紧握…大砍刀 throughout), and the chapter's handoff artifact C8S1-51 omits both the knife and 道具_大烟锅子 (last pipe state sits at -49). ch9's rule-9 承接 reads the 末镜台账, not shot -49. **Fix:** add 「宽背大砍刀: 爷爷携刀入堂屋（门内暗处）」 to -40/-51 and 「道具_大烟锅子: 横在身侧、锅头炽红」 to -51.
5. **P3 · r7 action polish.** C8S1-02: 「南面漏进的冷光落在两张老脸上，正脸可读」 — a lighting-legibility readout (dp/lighting domain) inside action. **Fix:** 删去「正脸可读」四字（照度读数已在 comp）。
6. **P3 · purpose honesty.** C8S1-40 is labeled `transition` but carries B21's payload — the run, the single look-back, and the first sighting of the 幽绿寒芒 (「缠斗中的刘婆子侧影正被火光映亮，她的一双眼睛已泛起幽绿寒芒」). **Fix:** transition→tension.

**ch10 findings:**

1. **P2 · r11 alt_take content-hold (3 of the chapter's 4 alt_takes).** The mark's alternative geometry is cited onto shots holding the 正拍 frame, so the promised alternative exists nowhere: C10S2-03 `alt_refs:['M1']` — mark: 「机器守在房心不动，画幅留在灯晕里的母子身上，门缝细线只占画幅边角」 vs the shot's own hold: 「门缝那线暖光端端正正留在画幅**正中**，定住半拍」 (door-centered, not mother-centered); C10S4-05 `alt_refs:['M2']` — mark: 「纯墙面八尾巨影帧（**无前景**、无尸鬼剪影）」 vs the shot's comp: 「灯晕与炕沿在画幅下中段」 (foreground present by design); C10S5-13 `alt_refs:['M4']` — mark: 「机器自**堂屋内朝南透过门框**拍」 vs the shot: 「**院内朝北**望正房门口」. Contradicts the file's own correct practice (ch8 M7→C8S1-37, ch10 S1-M3→C10S1-15 realize the alt as a standalone shot). **Fix:** re-frame those three comps to the mark's alt geometry, or spawn standalone alt shots as at C8S1-37.
2. **P2 · r5 prop regression (烟锅 un-lights itself).** C10S6-09: 「点火啜燃，锅头暗橙一点」→ -10: 「锅头暗橙一点」→ **-11/-12/-13: 「横在车板上她手边，未点火」** — the lit bowl reverts to unlit across three shots with no in-shot motivation, against L2 台账三 「燃起后橙红一点随手位」(persists). **Fix:** -11/-12/-13 未点火→锅头暗橙一点（B6点燃后随手位）。
3. **P2 · r5 L2备案 dropped (大黑狗 vanishes in C10S5).** L2 S5 atmosphere pins: 「大黑狗的在场备案：仍伏在豁口内一线血泊里未动（处置未叙、本章无人搬动），画幅带到豁口时保持此态」 — yet C10S5-01 and -04 both point the machine at the 豁口 (and the cart rolls through the breach twice, -01/-04) with no 大黑狗 in any prop_state or action after C10S3-04. The chapter's most沉的一块色 disappears from the account. **Fix:** add 「大黑狗: 伏尸豁口内一线血泊（未搬动）」 to C10S5-01/-04 prop_state.
4. **P3 · r7 lens-language in action (16 shots).** 画幅-family frame directions inside action prose: C10S1-01 「晃出画幅下缘」, -14 「满画幅是血污砖地」, -16 「盯着画幅下缘那枚额角」, -18, C10S2-01 「朝画幅左缘的屋门挪出」, -03, C10S3-02/-08/-12/-14/-15/-17 (「目光落回画幅下缘的尸身」…), C10S4-06 「顺竖幅坠出画幅」, C10S5-04/-05/-06 — vs **0 instances in ch8's 51 actions**, which wrote the same blocking world-space (-12 「她落定在长凳与刘婆子连线以南数步」). **Fix:** rewrite frame-relative clauses into world-space (盯着画幅下缘那枚额角→盯着脚边砖上那枚额角；满画幅是→满眼是).
5. **P3 · r8 pacing.** C10S4-10 carries B5's ~95-char line whole (「不打紧的…老婆子我才有机会将她送走。」) in one 15s shot while B2/B6 in the same scene were split 3-ways; C10S6-04 (~70 chars) borderline. **Fix:** split -10 at 没命了，/送走。 into two fragments on the same beat (and -04 at 有大机缘的， if boarding runs long).
6. **P3 · r5 麻绳 chain break.** Last state C10S3-24 「仍挽在父亲腕上」 (进屋) → C10S5 (父亲 on screen at -01/-02/-04 hauling the cart) drops the rope with no removal event. **Fix:** carry 「牵狗麻绳: 仍挽在父亲腕上」 through C10S5-01/-02/-04.
7. **P3 · over-invention (fire source pre-empted).** C10S6-09: 「就着怀里的火种点上」 invents a fire implement where L2 台账三 explicitly reserves it: 「staging option：若美术需，火柴或火镰由美术定、不进特写只取近手一星火光」. **Fix:** 就着怀里的火种点上→近手一星火光亮起（火具由美术定）。
8. **P3 · inherited typo (巅→颠).** C10S5-01/-02 「车轮巅过残骸」 copies L2 strategy's own typo (车轮**巅**过残骸的一跳) into both comp and action; 颠 is the word. **Fix:** 巅过→颠过 at both shots (and flag the L2 line for the same one-character fix).

### ch8-vs-ch10 comparison

| Axis | ch8 (51 shots, 1 scene, battle) | ch10 (94 shots, 7 scenes, epilogue) |
|---|---|---|
| dp materialization (all shots re-derived) | 51/51 faithful; zero contradictions of the zero-violation L2 | 94/94 faithful; zero contradictions |
| verbatim carry (joins, incl. splits) | clean (7 dialogue / 0 vo) | clean (19 dialogue / 5 vo, 5 split lines) |
| covers | 2 non-contiguous pull-in runs (P3) | fully clean |
| characters/roster semantics | 2 P2 sites (opposite resolutions) | 1 P3 site (same class) |
| alt_refs accounting | 11/11, incl. the 1 alt_take realized as shot | 21/21 cited but 3/4 alt_takes content-broken (P2) |
| prop_state | P3 (knife drop, thin末镜) | 2 P2 regressions + P3 (麻绳) |
| action register | world-space clean (1 P3 nit) | 16-shot frame-language leak (P2) |
| pacing vs 15s | clean | 2 flags |
| **verdict** | **L3-VALID (iterate) — 0 P1 / 2 P2 / 4 P3** | **L3-NEEDS-FIX (edit-pass only) — 0 P1 / 3 P2 / 5 P3** |

Pattern: the battle chapter (single scene, one continuous camera grammar) disciplined the allocator into its best behavior; the 7-scene epilogue stretched it across scene boundaries and the seams showed — prop ledgers that survive a scene cut are exactly the ones that broke, and the alt_take contract loosened where marks got sparser per scene. Both outputs share the same core strength (dp fidelity + verbatim carry) and the same core weakness (silent resolutions at L1/L2 seams instead of gap_note).

### What must change before L3 scales to ch7/ch9

1. **Written policy for frame-occupant vs cast-union** (the finding-1 class): strategy-mandated on-frame figures get declared in `characters` + `gap_note`, never dropped; validate-l3 gains the ⊆ cast-union check it currently lacks (it passed C8S1-46).
2. **alt_take doctrine: realize-as-shot.** Every alt_take mark gets either its own shot (M7/C10S1-M3 pattern) or a comp that matches the mark's stated geometry; citing the 正拍 shot as the alt is banned. Add a mechanical pre-check: alt_take mark reason vs referenced shot's comp (frame-center noun + machine position must match).
3. **Action world-space lint** in validate-l3: grep action for 画幅|机位|景别|俯拍|仰拍|出画|入画 — ch8 proves 0 is achievable; ch10's 16 would all have been caught.
4. **Prop-ledger regression lint:** detect keyword flips across consecutive shots (点火→未点火), and "prop present in scene N, absent in N+1 while its bearer is on screen" (大黑狗, 麻绳, 大砍刀) — all three misses were mechanically catchable.
5. **Mandate gap_note at seams** (0/145 today): cast gaps, prop silence, L2-internal conflicts, mark-vs-r6 collisions.
6. **ch9's L3 must open by承接 ch8's (repaired) 末镜台账** and close the KNOWN list in B2(g) — above all **大公鸡群's disposition** (no ch10-side authority exists; if ch9 doesn't resolve it, ch10's dawn yard is unaccountable), plus the knife transfer chain, the scar/blind-eye infliction, the dog's death, and the B25 last-jump resolution. Fix ch8 finding 4 BEFORE ch9's L3 runs, or ch9 inherits a knife-less handoff.
7. **ch7 note:** its L2 already exists (audit-clean); the same roster seams (吴父/大黑狗 as ch7-side cast names) will recur — bring policies 1 and 5 to that run.

**Bottom line:** the allocator's spine — dp fidelity to the DP authority and verbatim dialogue carry — is genuinely strong in both chapters (145/145 shots re-derived with zero geometry contradictions; every join byte-equal). What broke is everything that lives at the L1/L2/L3 seams: roster-vs-frame honesty, alt_take contracts, cross-scene prop ledgers, and (in ch10) the action-prose register. All 14 findings are one-line fixes; none re-allocates a beat. Repair ch10's 8 lines and ch8's 6, extend validate-l3 with the four cheap lints above, and the layer is ready to scale to ch7/ch9.

**VERDICT: ch8 L3-VALID (iterate) — P1: 0 · P2: 2 · P3: 4 · ch10 L3-NEEDS-FIX (edit-pass only) — P1: 0 · P2: 3 · P3: 5.**

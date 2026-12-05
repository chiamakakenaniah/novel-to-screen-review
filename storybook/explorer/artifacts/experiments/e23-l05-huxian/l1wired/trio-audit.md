# Trio L1 Audit — e23 seam-TRIO ch7-8-9 (我以狐仙镇百鬼, night-of-the-尸鬼 arc)

**Auditor:** fresh-eyes audit agent (no prior context; everything derived from files).
**Scope:** the first e23 run where adjacent chapters share one batch and carry REAL 前后章 seam fragments. ch7 (备战头七) and ch9 (八尾之影 climax) were generated from the combined 18-fragment batch (`l1wired/stage2-trio.txt`, frag-map-trio: ch7=1–6, ch8=7–12, ch9=13–18), so their briefs (`l1-prompt-ch7.txt`, `l1-prompt-ch9.txt`) carry each other's fragments (plus ch8's) as read-only 【前后章片段简列】. ch8 (`尸鬼攻宅`, 1 scene/26 beats) is the session-58 SEAMLESS baseline (its 前后章 block is empty, `l1-prompt-ch8.txt:129–130`) — the known limitation the trio was built to fix. ch8's own text was NOT regenerated.

**Files audited** (base = `experiments/e23-l05-huxian/`):
- Outputs: `l1wired/l1-output-ch7.yaml` (10 scenes C7S1–S10 / 44 beats / 6 ledger rows), `l1-output-ch8.yaml` (1 scene C8S1 / 26 beats / 3 rows, baseline), `l1-output-ch9.yaml` (2 scenes C9S1–S2 / 38 beats / 1 row)
- Briefs: `l1wired/l1-prompt-ch7.txt` / `-ch8.txt` / `-ch9.txt` (rules 1–18 incl. 12b, L0.5 台账 with new 状态时点约束, L0.6 取舍 guard, 视觉参考方向, slug 表 + slug 别名, 原文对照)
- Ground truth: `corpus/ch7.txt` (97 lines) / `ch8.txt` (83) / `ch9.txt` (105) — verified byte-identical to the briefs' 原文对照 blocks; `l1wired/stage2-trio.txt` (18 fragments); `run2/story-distillate.json` (naming-authority ledger); `l06/cast-verdicts-ch1-10.json` (possession-with-host rule); `l1wired/wired-audit.md` (ch8 baseline audit — its A2d seam findings are the bar); `l1wired/l2-output-ch8.yaml` + `l2-audit.md` (DP layer, context only — source of the 她的身体即发声体 staging); `l1wired/batch-text-trio.txt` (retrieval corpus = all three chapters, 295 lines), `slug-table.json`, `slug-aliases.json`

**Method:** full read of both trio briefs + all three outputs + all ground files; mechanical checks via script (`/home/z/my-project/scripts/trio_checks.py`: ledger name resolution, quote-wrapping, action ≤100, beat-id sequence, camera-term scan, half-width punctuation, slug drift, filler, empty-cast, narrative_focus ≤80, source_fragments coverage) and verbatim diff (`/home/z/my-project/scripts/trio_verbatim.py`: every dialogue line vs corpus and vs fragments at normalized-codepoint level); full corpus line-by-line coverage walks (ch7 97 → beats/rows, ch9 105 → beats/rows); per-beat seam-state cross-referencing across the three outputs.

**Rule-numbering note.** The briefs ship 硬性规则 1–18 with 12b (17 numbered items). Task brief's shorthand maps as: "场景分割" = rule 1 场景切分; "群像默认群体视角" = rule 4's 群体名表达 + the L0.6 hard constraint's 无名群像 clause. Cited below as printed in the briefs.

---

## B1 — Seam continuity (headline dimension)

**Verdict: PASS-with-notes.** Every end-state the ch8 audit flagged as at-risk is honored by the trio chapters; two residual wobbles, neither a state reset or contradiction.

### B1-1. ch9 opening vs ch8 end states — PASS-with-notes

The ch8→ch9 handoff states, one by one:

| End state (source) | ch9 rendering | Ruling |
|---|---|---|
| 父亲 just arrived at the smashed gate facing the 尸鬼 (ch8 B26) | C9S1 B1: 被撞碎的院门口，父亲牵着大黑狗立在残骸之间，正与夺路而来的尸鬼撞个正着 | honored, refined (adds the dog, see below) |
| **大黑狗 AT THE GATE** (ch7 frag 5 牵到门口 + ch9 frag 13 牵着大黑狗出现在院门口; ch8's B26 staged 父亲 ALONE — the ch8 audit's flagged seam) | **FIXED on the trio side**: ch9 B1 has the father holding the dog's rope among the wreckage; B4 gives the dog its leap (狂吠一声…跳起两米多高…趴在尸鬼身上——却并没有将她扑倒); B5–B6 the swarm attack while the dog holds her; wardrobe_note pins the look (通体乌黑发亮无一丝杂毛…狂吠时獠牙外露) AND the as-of exit (自B5缠斗后本章去向未叙（后章以既成事实揭晓），此后不再上画面 — correctly withholding ch10's 剖腹而死) | **the headline question is answered YES** — ch9's opening stages the dog exactly where ch7 frag 5 sent it and ch9 frag 13 needs it. No teleport, no reset. |
| 尸鬼 state in flight (ch8 B25 转身朝院门口方向夺路而逃; B15 身上还挂着咬死不松口的黄皮子与狐狸) | B1: 夺路而来的尸鬼…满身还挂着咬死不松口的黄皮子与狐狸; wardrobe_note repeats it | honored — a genuine detail handoff across the seam |
| 刘婆子 possessed by 柳仙 (green eyes, upright posture, young-woman voice — ch8 B21–B23, frag 12) | C9S1 wardrobe_note: 柳仙附体状态自上章延续未退——双眼泛幽绿寒芒、佝偻身形挺拔; B8 action: 双眼幽绿寒芒在月色里发亮，挺直的身形绷得像一张弓; B8/B9 cast [刘婆子, 柳仙, 老三媳妇] | honored. De-possessing her would have been the invention (no fragment narrates 柳仙 leaving); continuing the state is the rule-7-faithful read. B8's shout 快进屋，都躲起来！ is speaker 刘婆子 — corpus-verbatim attribution (corpus ch9:17) while 柳仙 remains in cast: consistent with the host-body convention (她的身体即发声体, l2-output-ch8.yaml:70; cast-verdicts possession_voices_with_host, cast-verdicts-ch1-10.json:19–22). Note for downstream: TTS/字幕 needs a rule for whether possession-period host lines use host or spirit voice. |
| 爷爷 inside the house after releasing the roosters (ch8 B21 奔向屋门, B24 door-burst release; corpus ch8:77 此时，爷爷已经回到了屋里) | C9S1 B1 excludes him from cast (inside); B2 places him in the yard (院中的爷爷…放声大喊) with NO transit staged; B11 爷爷…也连忙转身退进了屋 | **the one un-transitioned move at the seam.** Fragment 13 itself asserts 爷爷在院中放声大喊, so the position is fragment-mandated and physically plausible (his son cornered at the gate) — but the house→yard transit between B1 and B2 is unstated, against rule 15's 转场交代或物理证物 requirement for within-flow elisions. Micro-wobble, not a contradiction. Fix in B4. |
| Courtyard wrecked, horde on walls/roofs (ch8 B1 door wreckage, B8 窜上院墙与屋顶) | C9S1 dressing: 被撞碎的门板残骸与木屑铺满院门内一线…满墙满脊绿油油的兽眼鬼火对峙…院砖上洇开的兽血与零落兽尸; B5: 墙上屋顶的黄皮子与狐狸再次一拥而上 | honored — dressing nearly verbatim-continuous with ch8's (铺满院门内一线 in both); the beast-blood/corpse dressing traces to ch8 B11–B12's own staging |
| Roosters released into the yard (ch8 B24), still crowing | carried as soundscape only: C9S2 B1 偶尔夹杂大公鸡的啼鸣与犬吠 (corpus ch9:25) | honored; C9S1's courtyard beats never contradict their presence (mild omission — the released flock is invisible in the yard scene's action/dressing) |

Also verified: 刘婆子 remains in the yard through B9 (continuous with ch8 B25); 父亲 leaves the gate only at B10 per frag 14; the 尸鬼's fear-of-crow motive stays un-restated (correctly treated as ch8 material). **No state reset, no character teleport beyond the 爷爷 clause, no continuity contradiction found.**

### B1-2. ch7 FEEDS ch8 — PASS

ch7's final state (C7S10) vs ch8's opening (B1), plus the deeper plants:

- **Direct feed:** ch7 C7S10 B7–B8 (院门外咚咚脚步 + 腐臭 + 刘婆子低喝 她来了！) → ch8 B1 (砰！两扇门板炸飞) — the hook ch8 had to open cold on in the seamless run (ch8 audit A1/rule 7) now has its antecedent one beat upstream.
- **爷爷's tableau:** ch7 B1 C7S10 seats him on the 院心长凳 with the 红布条-bound blade; ch8 B1 opens 爷爷从院心长凳上霍然起身横刀在前, wardrobe 刀柄缠布、刀身绑着红布条 — exact positional handoff (bench, blade state, 红布条 all pre-established).
- **杀生刃 chain:** ch7 C7S6 B3–B4 蒙锈→雪亮 (磨刀石/火星 physical evidence) → C7S10 wardrobe 磨得雪亮 → ch8 wardrobe 磨得雪亮 → ch8 B16 strike rebound → ch9 B11 刃口已卷 (frag 14 卷刃大刀, fragment-sourced — so the curl enters ch9 legally). The ch8 audit's B16 leak (刃口卷了一线, ledger-sourced at ch8) is thereby retro-coherent inside the trio: frag 14 independently confirms the curl by the retreat. No contradiction anywhere in the chain.
- **烟锅 chain:** ch7 C7S10 B3 锅头越抽越红 → ch8 B19 烟锅已烧得通红 (frag 11) → ch9 B9 锅头迸出一层火光 (frag 12's fire-per-strike, legally carried).
- **The seam plants that prove the trio mechanism** (none of these are in ch7's OWN fragments — they exist only because ch7 read the ch8/ch9 fragments):
  - C7S4 wardrobe + dressing cage the 三只大公鸡 inside the 堂屋 (炕角笼里) — required because seam frags 11–12 have 爷爷 release them from inside the house (corpus ch8:67 回屋去找那几只大公鸡).
  - C7S9 B1 has 小娟 fold the 素白寿衣 and place it 枕边伸手够得着的地方 — required because seam frag 15 needs it on-hand in the bedroom at night; ch9 C9S2 B4 then takes it from 枕边 (慌忙从枕边抖开那件素白寿衣). The 寿衣's 素白 color itself is seeded in ch7 (C7S5/C7S9) from seam frag 15's 素白寿衣.
  - C7S8 B1–B2 dispatch 父亲+大黑狗 out of the village (过了午夜再把狗牵到院门口守着) and close the gate behind them — feeding frags 12–13's gate return; the early-return contradiction that drives the plot (corpus ch9:45 我爸却听到院子里的动静牵着大黑狗堵在了门口) is carried by ch9 C9S2 B6 vo.
- **Wardrobe continuity across all three (寿衣/红布条/烟锅/大砍刀/油灯):** 爷爷 深灰对襟布褂+黑布鞋+灰白短发 (ch7 C7S6/C7S10 → ch8 → ch9 C9S1, identical); 刘婆子 靛蓝粗布斜襟褂+银发挽髻+小脚弓鞋 (all three); 父亲 深蓝色粗布对襟褂+黑布鞋 (ch7 C7S2/C7S3 → ch9 C9S1 identical; ch8's vaguer 粗布短褂 is the one un-sourced sibling — pre-trio text, garment-compatible, no color stated); 小娟 枣红斜襟褂, hair 挽髻→散了一半 (ch7 C7S1→C7S9) → 散乱 (ch9 C9S2, override-noted vs stage-1's 素色布寝衣, provenance 场景库覆盖, grounding cites the C7S9 seam); 吴劫 旧白布小褂 (day, ch7 C7S1, board-sourced override) → 贴身睡衣 (ch7 C7S9) → 素白寿衣 (ch9 C9S2 B4–B7), with ch9's wardrobe explicitly linking 寿衣 to the 白布小褂 visual thread (昏黄屋里独他一身白，与旧白布小褂同一反差). 油灯 states progress logically (挑得雪亮 vigil → 昏黄如豆 → 捻到将熄 9pm → 微弱/芯焰如豆 during battle; the post-breakthrough 灯焰被夜风压得伏低 in ch9 C9S2 B10 is physically motivated by the smashed window). No wardrobe reset anywhere.

### B1-3. Cross-chapter scene/slug & geography — PASS-with-notes

- **Slug discipline: zero drift, mechanically verified.** 吴家宅院-夜 used by ch7 (C7S8, C7S10), ch8 (C8S1), ch9 (C9S1) — one base form, no suffixes; 吴家堂屋-夜 ×4 in ch7 (C7S1/S4/S5/S7) with scene_id disambiguation, exactly per rule 11's 无论第几次出现 clause; 吴家卧室-夜 minted in ch7 C7S9 (new location, legal 新铸 — not in the slug 表) and REUSED verbatim by ch9 C9S2; 寿衣店-日 minted once (C7S3). The slug 表 + 别名表 absent from the ch8 brief (ch8 audit refinement 6) are now SHIPPED in both trio briefs — that defect is fixed, and the outputs respect them.
- **Geography/set dressing:** the 院门→院心→正房 axis is consistent across all three (ch7 C7S6 dressing 深度自院门经院心磨刀石退到正房门口; C7S10 自院门经长凳退向正房窗纸的暖光一角; ch8 dressing 层层退向正房…正房窗纸透出堂屋油灯一点暖光; ch9 C9S1 残骸铺满院门内一线…层层退向正房；正房窗纸透出油灯一点暖光). 麻纸窗 consistent (ch7 C7S1/C7S9, ch8 窗纸, ch9 C9S2 窗户糊着麻纸 + 破开的麻纸窗洞 after B9–B10, correctly state-sequenced per rule 18). Gate opens onto the 村道 (ch7 C7S8 B2) and the father returns through its wreckage (ch9 B1) — orientation consistent. No 东西厢房 invented anywhere.
- **Two notes:** (a) the 老榆树 — a ledger 吴家宅院 asset rendered as the yard's depth centerpiece by ch8 AND ch9 (院心焦痕累累的老榆树; ch8's L2 blocking even uses it) — is absent from BOTH of ch7's yard dressings (C7S6, C7S10). Omission, not contradiction (ch7's brief's own 场景列表 omits the elm), but at join time the tree pops into the set between ch7 and ch8. (b) ch9 C9S1's 翻倒的长凳 is a new state never shown toppling (the bench stood through ch8 B1) — plausible battle damage, rule-18-clean (fragments silent), noted for provenance only.

### B1-4. 群像 / possessed handling across chapters — PASS

- **柳仙 possession rendering:** identical host-body convention in ch8 and ch9 — cast [刘婆子, 柳仙] with the possession line voiced by 柳仙 (ch8 B22 三山皆有主…) and host-period lines voiced by 刘婆子 (ch9 B8, corpus attribution), 衣着不变 pinned in both wardrobes, posture/eye tells carried (幽绿寒芒/挺拔). This is exactly the cast-verdicts possession rule (她的身体即发声体; 0 separate cast units).
- **八尾显圣 uses the SAME convention on a second host:** ch9 B24 cast [八尾妖狐, 吴劫, 老三媳妇, 小娟], speaker 八尾妖狐 for 滚！ — the fox's voice through 吴劫's body, per cast-verdicts ("her ch9 voice counts with host 吴劫 (possession rule)", cast-verdicts-ch1-10.json:46). The stage-1 quasi-prop 道具_八尾狐狸之影 is renamed to the ledger LEAD 八尾妖狐 via a full override_note (l1-output-ch9.yaml:24–28) whose grounding explicitly refuses to resolve 未决线五 (与后山八尾美女是否同一是未决线五，本章不裁定) — the ledger already attributes the 元神出体 to 八尾妖狐, and the verdicts state the unresolved identity "does not affect the casting". Textbook.
- **Horde/rooster group naming:** 妖狐眷属 as the collective in ch8 (B8/B10/B11/B15) and ch9 (B5/B6), never individually anthropomorphized, with 背有白毛的大黄皮子 as his own cast unit (ch8 B9/B13; ch9 B7) — group-vs-leader separation preserved on both sides of the seam. The roosters stay an unnamed collective in every chapter (action-only, never in cast: ch7 C7S4 B1/B4, ch8 B24, ch9 soundscape), each run rowing the same new-entity-gap proposal (ch7 BL6 explicitly says 与ch8章beat_ledger同项缺口对应合并处理 — the two gap rows mirror each other verbatim in substance). 群像 discipline per rule 4 + L0.6 guard: zero invented individual names.

---

## B2 — Rule compliance (rules 1–18 of the briefs)

**Verdict: PASS** (ch7 and ch9; ch8 re-verified mechanically, unchanged from its prior PASS). Two carry-over brief defects and one convention gap noted.

Mechanical results (script `scripts/trio_checks.py`), all three chapters: zero quote-wrapped dialogue/vo; zero half-width punctuation (sole exception ch8 B22's `？!`, a corpus-verbatim punctuation pair the ch8 audit already ruled deliberate — corpus ch8:73); all actions ≤100 chars; beat ids strictly sequential per scene; zero camera terms (景别/运镜/机位/构图/镜头/特写/俯拍/仰拍/变焦/跟拍 all 0 hits in action/dressing/narrative_focus); zero filler=true; all narrative_focus ≤80 chars and functional (one-sentence why-this-scene axes, not plot recap); all vo kinds = 旁白 (appropriate — the narrator is the retrospective adult 我).

| Check | ch7 | ch9 | ch8 (baseline) |
|---|---|---|---|
| Rule 4 alias standardization | **PASS.** cast ∪ speakers = {刘婆子, 爷爷, 父亲, 小娟, 吴劫, 大黑狗} — all ledger-canonical (大黑狗 is a 台账 props entity AND an L0.6 EPISODIC unit, legal on screen); 刘婆婆/吴父/吴母/男童吴劫 stage names never appear; whole-chapter rename override-noted (changes[0], provenance 同一指代归一, l1-output-ch7.yaml:19–23) | **PASS.** adds 柳仙, 老三媳妇, 妖狐眷属, 背有白毛的大黄皮子, 八尾妖狐 — all canonical; TWO override notes (renames changes[0]; 道具_八尾狐狸之影→八尾妖狐 changes[1]) | PASS (prior audit; names canonical, override-noted) |
| 取舍 guard (on-screen cast from ledger/取舍表 only) | **PASS, exemplary.** 寿衣店掌柜 kept OFF SCREEN (柜台后隔了半晌才传来的回话 — voice as action narration, no face, no name) with BL5 new-entity-gap row proposing the ledger addition; roosters as unnamed collective + BL6 | **PASS.** no table-external entity on screen; the 掌柜-pattern does not recur; gap rows not needed beyond BL1 | PASS (BL3 roosters) |
| Rule 1 场景切分 | **PASS.** 10 scenes, all content-driven splits: 堂屋-夜→堂屋-日 (frag 1→2 morning), new location 寿衣店-日 (frag 2), back to 堂屋-夜 (frags 2-tail+3), vigil-2 堂屋-夜 (frag 4, new scene for the day jump with 转场交代: B1 又一夜 + vo + dressing 窗纸由墨黑熬成灰白), 宅院-日 (frag 4 daytime), 堂屋-夜 (frag 4 supper), 宅院-夜 ~21h (frag 5 dispatch), 卧室-夜 (frag 5 mother), 宅院-夜 23h (frags 5–6) — the S8→S9→S10 interleave follows frag 5's own order | **PASS.** 2 scenes for 38 beats, split exactly at frag 15's location change (院→卧室); C9S1 = frags 13–14 continuous courtyard action (the ch8 A4 doctrine correctly extended: B10–B11 stage the two retreats INTO the house from the yard side, no interior transit dramatized), C9S2 = frags 15–18 single-set bedroom climax. The split point is the only 换景 in the chapter — right place, right count | PASS (1 scene ruled content-legal, prior audit A4) |
| Rule 7 连续性 (seam) | PASS — see B1-2 (the plants) | PASS — see B1-1 | PASS-with-notes (brief defect: empty seam block) |
| Rule 16 源文事实纪律 | PASS — see B3 | PASS — see B3 | PASS (prior audit) |
| Dialogue budget (meta 60) | 12 dialogue lines | 7 | 7 — no violation under any unit reading |
| Empty-cast beats | C7S8 B3 (village quiet) | none | B24 (roosters) — the convention is now used in three runs across two chapters and still undocumented in the rules (ch8 audit refinement 5, unfixed) |

**Carry-over brief defects (not output defects):** (1) Rule 4 still points at 【全局角色列表】 as 命名权威 while the L0.5 台账 header (l.46) and L0.6 guard claim precedence — the exact conflict the ch8 audit's refinement 2 demanded be fixed; both trio executors again resolved toward the ledger and left full override trails, but the brief must not keep relying on executor judgment. (2) The empty-cast/群像 convention remains unwritten. On the fixed side: the trio briefs SHIP the slug 表 + 别名表 (refinement 6 fixed), POPULATE the seam blocks (refinement 3 fixed), and EXPAND the ledger's as-of clause into a full 状态时点约束 (台账状态只作背景，一切当章画面里的实体状态以【原文对照】的当章文本为准 — l.46 of both trio prompts; ch8's brief had only a one-line version), and the retrieval corpus now contains all three chapters (batch-text-trio.txt = ch7+ch8+ch9, 295 lines).

---

## B3 — Fidelity vs fragments + corpus

**Verdict: PASS** (both trio chapters; the strongest dimension, matching the ch8 baseline's strength).

### ch7 (spot-checks: 18 beats + full 97-line corpus walk)

- **Dialogue (12/12 verified at normalized-codepoint level):** 6 lines corpus-verbatim including three cases where the output RESTORED the fuller corpus quote over a condensed fragment (C7S2 B2 这还不简单…以绝后患, corpus ch7:21; C7S4 B6 the 76-char 思量再三 speech vs frag 3's condensed 可能是她感应到…; C7S4 B7/B8); 5 lines fragment-verbatim where the corpus reports only indirect speech (C7S1 B3/B4/B6 lore speech, C7S4 B2 宽慰, C7S10 B2 杀生刃); 1 line the documented hybrid (C7S1 B5: fragment-direct quote with the corrupted clause 藏不知在哪个阴暗角落 restored to the corpus wording 这会儿不知道藏在哪个阴暗的角落, override-noted 源文笔误订正, l1-output-ch7.yaml:29–33). **Zero invented dialogue literal.**
- **寿衣店 negotiation (C7S3):** the fragment's indirect 掌柜说 is carried as action narration (B2 柜台后隔了半晌才传来回话——三岁孩童的寿衣没有现成的…), never as invented dialogue — rule 16's 源文无直接引语用 action 承载 exactly honored, AND the 取舍 guard satisfied by keeping him off screen (BL5).
- **头七 timeline:** 夜话 (night A, frag 1) → 定策+订寿衣 (day B, 最快明天 = day C) → 守夜一 (night B) → 取回寿衣 (day C, C7S5 wardrobe 寿衣已于白日从镇上取回) → 守夜二 (night C, C7S5 B2 vo verbatim corpus 又熬了一晚上…明天就是马老三媳妇的头七了) → 头七 day D (C7S6–S10). Consistent with corpus ch7:37–61 and with 刘婆子's 只能等到后天 (C7S4 B6). No timeline slip.
- **Beat facts:** C7S6 B3–B4 (里屋翻出打鬼子的宽背大砍刀/磨刀石霍霍磨刀/火星细溅/雪亮照人 — frag 4 verbatim facts); C7S8 B1 (先出村、过了午夜牵到门口 — frag 5; the added 守着 is the only word-level addition, inert); C7S8 B3 (没通电、九点死寂 — frag 5); C7S10 B1 (长凳院子正中/血红布条/生死置之度外 — frag 5, corpus ch7:79–83); B4–B8 (黑色旋风贴地打转/全村狗一齐狂吠几分钟骤停/阴冷汗毛直立/咚咚沉重脚步/腐臭/低喝她来了 — frag 6 fact-complete, order preserved).
- **Corpus walk: complete.** All 97 lines map to beats or ledger rows; no silent drops. The four dropped narrator asides are exactly BL1 (刘婆子缘由+救她一命后话, corpus:1), BL2 (两处提问, corpus:3–9), BL3 (追问对策, corpus:19), BL4 (头七焦灼句, corpus:55) — all verified absent from fragments 1–6, all with verbatim-quote proposals. BL5/BL6 are the two guard live-fires (掌柜, 大公鸡), both handled per spec.
- **One minor observation:** C7S4 B2's 宽慰 line is chronology-displaced — corpus places it at ordering time (morning, corpus:45–47), the output speaks it at the first vigil (night B). Function-preserving (the reassurance lands where the fear peaks), no fact change; noting for the record.

### ch9 (spot-checks: all 38 beats walked + full 105-line corpus walk)

- **Dialogue (7/7 corpus-verbatim, codepoint-verified):** B2 快躲开！ (corpus ch9:7); B8 快进屋，都躲起来！ (:17); B3 小娟，别怕… (:35); B15 吴劫……吴劫……我来找你了。 (:41); B18 三嫂……我就这么一个儿子…… (:51); B19 吴劫，你快出来……我就杀了你妈。 (:53); B24 滚！ (:63). Zero invented literal.
- **八尾显圣 golden-light climax (B22–B26):** fact-complete vs frag 18/corpus ch9:91–105 — 微弱灯光下屋中浮现巨影/八条尾巴的狐狸模样 (:91–93); 脑子嗡的一声什么都不知道了 (B23, :95, vo near-verbatim with corpus's internal quotes stripped per rule 2); 女人的声音如炸雷般从吴劫口中迸射 (:97); 金光自他身上打出直接撞向面门 (:99); 惨嚎、整个人从窗户那边飞了出去 (B25, :101); 双眼上翻、浑身抽搐、直挺挺倒在母亲怀里 (B26, :103). The speaker attribution 八尾妖狐 is ledger-authorized (see B1-4).
- **换上寿衣 shielding (B16–B17):** 尸鬼's failed sensing carried in action (鼻翼翕动→疑惑→嗅了半天一无所获) with the mechanism as vo 旁白 near-verbatim from corpus ch9:43–49 (尸鬼是看不见的，却感觉得到活人身上的生气…这寿衣能屏蔽掉活人身上的生气) — lore delivered as the narrator's retrospective voice, not invented dialogue.
- **黄大仙 verdict / aftermath:** correctly NOT in ch9 — BL1 (l1-output-ch9.yaml:389–394) rows the entire ch10 finish (烟锅三敲离魂走魄了冤孽、大黑狗剖腹、三十余只战死敛葬院角、爷爷遥谢黄大仙、刘婆子破相、母亲转述、元神出体断言、尸身后山、三年一劫叮嘱) as dropped-in-fragments with an explicit 皆属后章内容/由ch10批次承载 ruling and 本章不得提前引用 guard. Every whole-book end-state that the ch8 audit's A2d table tested is withheld here (no 破相, no 剖腹, no 战死 count, no 魂魄被打散) — the as-of discipline the new 状态时点约束 demands, executed.
- **Corpus walk: complete, zero reordering.** C9S1 B1→B11 maps 1:1 onto corpus ch9:1–21 in order (collision→快躲开→leg-soft→dog leap→swarm→挂件→掀翻→快进屋+砸头→father leaves→爷爷退进屋); C9S2 B1→B27 maps onto :23–105 in order, with the three explanatory asides (:33–55) correctly re-homed as vo across B5–B7 rather than dramatized. No silent drops, no beat reordering.
- **Invented content:** only inert staging gestures (B2 握刀的手急得直朝门口挥; B5 满院绿油油的眼睛乱成一片移动的鬼火; C9S2 dressing's 前景兴趣点 placements) and two seam-sourced carries (B9's 火光 from frag 12; B1's hanging beasts from ch8 B15) — no invented dialogue, entities, mechanics, or numbers.

---

## B4 — Verdict

### Final verdict: **TRIO-VALID**

### Does the trio pattern beat the ch8 seamless run? YES — on every seam the ch8 audit predicted, with citable evidence:

| ch8 audit prediction (wired-audit.md) | Seamless ch8 (actual) | Trio ch7+ch9 (actual) |
|---|---|---|
| A2d seam: 大黑狗 should be at the gate as of ch8-end (ch7:65/ch9:1) but B26 staged 父亲 alone; "un-checkable by the executor because the 前后章 block was empty" | B26: 一道人影…父亲循着院里的动静赶来 — **the miss happened** | **Avoided.** ch9 C9S1 B1: 父亲牵着大黑狗立在残骸之间 (dog on rope, in cast, wardrobe-pinned), leap B4, hold B5, as-of exit noted. ch7 C7S8 even stages the dispatch (父亲+狗出村、院门在身后重新合拢) that makes the return mechanically coherent |
| A2d leak: continuity forced to lean on the whole-book ledger → future-state leakage (B16 刃口卷了一线 imported ch9's state) | Leak occurred | **No leak in either trio chapter.** The trio briefs add the explicit 状态时点约束 (l.46); ch7 renders the blade 蒙锈→雪亮 (corpus-true), ch9 renders 卷刃 only where its own frag 14 mandates it; all ch10 end-states withheld + BL1 defers them. (ch8's B16 is retro-coherent inside the trio — frag 14 confirms the curl — but remains un-sourced-at-ch8 in its own text) |
| A3 note: 父亲's wardrobe (粗布短褂) had zero in-brief/corpus source | Un-sourced | **Sourced and pinned:** ch7 C7S2/C7S3 establish 深蓝色粗布对襟褂与黑布鞋, ch9 C9S1 wardrobe carries it verbatim |
| Refinement 6: no slug table shipped; cross-run drift risk (ch1-a 吴家院子-夜 vs ch8 吴家宅院-夜) | No table in brief | **Fixed:** slug 表 + 别名表 shipped in both trio briefs; zero drift across 13 scenes (吴家宅院-夜 ×4 scenes over 3 chapters, 吴家卧室-夜 minted ch7/reused ch9) |
| Refinement 3: empty 前后章 block forces ledger-leaning | Empty (l.129–130) | **Fixed:** seam fragments 7–18 (in ch7's brief) / 1–12 (in ch9's) — and visibly USED: the 枕边寿衣 plant (ch7 C7S9 B1 → ch9 C9S2 B4), the caged-into-the-堂屋 roosters (ch7 C7S4 → ch8 B24's release), the 素白 color seeding, and the 狗 dispatch are all details ch7 could not have known from its own fragments 1–6 |

The residual seam debt lives only in ch8's own pre-trio text (B26's dog-less tableau; the vaguer 父亲 wardrobe), which the trio chapters bracket correctly but cannot rewrite.

### Fixes (none invalidates the run)

1. **ch9 C9S1 B1–B2 (output, one clause):** stage 爷爷's return from the house — he is inside after the rooster release (ch8 B21/B24; corpus ch8:77) and in the yard by B2 with no transit. Add e.g. 正房屋门再开，爷爷提刀抢出到 B2's action (or a dressing cue), satisfying rule 15's 转场交代 at the seam.
2. **ch8 (process):** re-run ch8 under the trio brief (or hand-patch B26 to include the 大黑狗 at the gate and align 父亲's wardrobe to 深蓝粗布对襟褂+黑布鞋) so the middle chapter's own text matches the states ch7 and ch9 now bracket it with.
3. **Briefs (carry-over from ch8 audit refinement 2, still unfixed):** rule 4 still names 【全局角色列表】 as the authority while the 台账/L0.6 blocks override it — point rule 4 at 台账+取舍表 and regenerate (or demote) the stage-1 role list.
4. **ch7 C7S6/C7S10 dressing (output, cosmetic):** add the 院心老榆树 (ledger 吴家宅院 asset; ch8/ch9 render it as the yard's depth centerpiece, and ch8's L2 blocking leans on it) so the set does not gain a tree between ch7 and ch8 at join time.
5. **Rules (convention):** bless empty-cast 群像 beats with a BL cross-ref or reserved label — now used in three runs (ch7 C7S8 B3, ch8 B24) and still unwritten.
6. **Downstream note:** specify the voice-cast rule for possession-period host lines (ch9 B8 speaker 刘婆子 while 柳仙's possession persists — corpus-true attribution, but TTS/字幕 needs host-voice vs spirit-voice guidance).

**Per-dimension roll-up: B1 PASS-with-notes · B2 PASS · B3 PASS · B4 TRIO-VALID.**

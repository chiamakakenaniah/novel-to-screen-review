# Book L1 Audit — e23 ch1-10 (我以狐仙镇百鬼, first full-ten-chapter join)

**Auditor:** fresh-eyes book audit agent (no prior context; everything derived from files).
**Scope:** the SEVEN NEW chapters (ch1-6, ch10) of the wired L1 screenplay layer, plus the FIRST-EVER cross-book continuity pass ch1→ch10. ch8 (wired-audit.md) and the ch7-8-9 seam trio (trio-audit.md) are already ruled WIRED-VALID / TRIO-VALID; they are used here as the quality bar and re-touched only for cross-book checks (their texts were NOT re-audited).

**Files audited** (base = `experiments/e23-l05-huxian/`):
- New outputs: `l1wired/l1-output-ch{1,2,3,4,5,6,10}.yaml` — 52 scenes / 257 beats / 74 dialogue lines / 14 ledger rows
- Bar (prior-validated): `l1wired/l1-output-ch{7,8,9}.yaml` (13 scenes / 108 beats), `l1wired/wired-audit.md`, `l1wired/trio-audit.md`
- Briefs: `l1wired/l1-prompt-ch{1..6,10}.txt` (rules 1-18 incl. 12b; L0.5 台账 with 状态时点约束; L0.6 取舍 guard; 视觉参考方向; slug 表 + 别名表; 原文对照)
- Ground truth: `corpus/ch1-10.txt`; `l1wired/stage2-{A,B,C}.txt` (fragments; ch1=A1-6, ch2=A7-12, ch3=A13-18, ch4=B1-6, ch5=B7-12, ch6=B13-18, ch10=C7-12 with C1-6=ch9 read-only seam); `l1wired/batch-text-{A,B,C}.txt` (retrieval corpora: A=ch1-3, B=ch4-6, C=ch9-10); `run2/story-distillate.json` (naming authority); `l06/cast-verdicts-ch1-10.json` (取舍表, possession + 黄大仙 collision rules)

**Method:** full read of all seven outputs, all ten corpora, batches A/B/C fragments, both prior audits, ledger + verdicts; mechanical checks via `/home/z/my-project/scripts/book_audit_checks.py` (ledger name resolution, quote-wrapping, action ≤100, beat-id sequence, camera terms, half-width punctuation, slug suffix drift, filler, empty-cast, narrative_focus ≤80, dialogue budget); codepoint-level dialogue diff via `/home/z/my-project/scripts/book_verbatim_diff.py`; vo/narration drift scan via `/home/z/my-project/scripts/book_vo_scan.py`; per-chapter line-by-line corpus coverage walks; 原文对照-block vs corpus diff (content verified identical for all ten chapters after stripping a stale `第N章` marker line — see B2 note).

---

## B1 — Cross-book continuity ch1→ch10 (headline dimension)

**Verdict: FAIL (surgical — every break is a line-level fix; no regeneration needed).**
The six *state* threads (props, timeline, positions, arcs) join remarkably well; the failures concentrate in one layer — **costume/weather/set-dressing** — where three visible contradictions and one systemic season break exist.

### B1-1. The state threads — all PASS

| Thread | Evidence chain | Ruling |
|---|---|---|
| **老榆树** (ch1 cold-open payoff → ch7-10 centerpiece) | ch1 C1S1 B2 (第十九道雷正劈在院心那棵两人合抱的老榆树上…黑烟) → C1S8 dressing (半边焦黑、残烟将尽) → C1S9 (窗纸外老榆树的焦影) → ch2 ×6 (C2S3/S6/S8/S11 焦黑 thread incl. the 3-year montage 影子随季节疏了又密) → ch3 C3S1/S4 (雷痕犹在/焦黑) → ch4 C4S5/S7 (present) → ch7 C7S6/S10 + ch8/ch9 (焦痕累累 — trio) → ch10 C10S1 (焦痕累累的老榆树 in depth) | PASS. The scorched tree is established in ch1's cold-open and never un-scorched. Residual: the tree is absent from ch5 (no yard scene — fine) and from ch6's two yard dressings (C6S3, C6S6) and from ch7's (trio-audit fix #4, still unfixed) — omission-class gaps at join, not contradictions. |
| **吴劫's 怪胎 reputation** | ch1 C1S8 B2 (交头接耳 as action narration, no invented gossip dialogue — the exact spot the unwired ch1-a run invented lines, wired-audit A2a) → ch2 C2S4 (当面孤立 + vo 丧门星 verbatim corpus ch2:23) → ch3 C3S2 B2 (喝血的怪胎 shout, corpus-verbatim) + C3S1 B1 vo (人人避我如蛇蝎) → ch4 C4S4 (村中街巷 gossip; vo blames him, corpus ch4:47) + C3S6 B3 vo (才只是刚刚开始, corpus ch3:87) → ch5-10 silent | PASS — corpus-tracked: the corpus itself lets the slur go quiet after ch4 (the ghost visits and the war are private); no thread break, no invention. |
| **黄皮子/妖狐眷属 arc** (ch1 bowing → ch10 敛兽) | ch1 C1S8 B4 (齐刷刷跪下拜三拜) → ch2 C2S6-C2S8 (brick-throw → 兔血 → nightly offerings montage) → ch3 C3S3 B3/C3S4 B3 (草丛绿眼 witnessing) → ch4 C4S8 B5-B8 (绕棺三圈、拍棺三下 — 背有白毛的大黄皮子 solo) → ch5/ch6 correctly absent (corpus has no beasts in the revenant/fetch arcs) → ch7-9 war (trio) → ch10 C10S3 B2-B4 (黑狗剖腹、三十多只 corpse count、遍体血口的大黄皮子率众离去、爷爷遥谢黄大仙) | PASS. Group-vs-leader separation preserved throughout; the ch10 黄大仙 address correctly maps to 背有白毛的大黄皮子 (cast-verdicts collision config, `cast-verdicts-ch1-10.json:24`). |
| **小娟's fear/health arc** | ch1 C1S4 B4 (咬血 → 深深的恐惧) → ch2 C2S5 B3 (默默垂泪) → ch5 C5S1 B3/C5S3 B3 (吓得发不出声/哭出声) → ch9-10 (护子 + the only eyewitness of the 八尾影, C10S4 B2). Wardrobe signature 枣红斜襟褂 carried ch2(C2S2)→ch3(C3S6)→ch4(C4S7)→ch6→ch9(C9S2)→ch10 C10S2 | PASS (one intra-ch10 break, B1-4). |
| **爷爷的大刀** (first on-screen: **ch2** C2S6 B7; final state 卷刃/被夺 by ch9) | ch2 (宽背大砍刀, 刃口一线寒光, 平日裹布收着 — sets up ch7's 里屋翻出) → ch5 C5S1 (雪亮, override-noted 卷刃大刀→刃口完好 citing the 状态时点约束 — the ch8-audit refinement-1 rule working) → ch7 (蒙锈→磨得雪亮+红布条, trio) → ch8 (strike rebound; B16's 刃口卷 retro-coherent per trio) → ch9 (卷刃+被夺, corpus ch9:27/69) → **ch10 C10S2 wardrobe: 空手无刀——…下落未叙（台账），本章不得回到爷爷手中** — the as-of discipline executed to the letter | PASS — the book's best-behaved prop thread. |
| **头七 timeline** (death ch3-end → 停灵三日 ch4 → countdown ch5 → fetch ch6 → vigils+battle ch7-9 → aftermath ch10) | ch4 C4S1 B4/C4S8 B1 (停放三天→下葬); ch5 C5S1/C5S3 (还有四天 on burial night, 还有三天 next night — verbatim); ch6 C6S1 B1 (连着上门两夜) + B3 (fetch next dawn); ch7 (trio: 只能等到后天 / 明天就是头七, verbatim); ch10 C10S7 (三天之后，我醒了) | PASS at output level — every chapter carries only its own corpus numbers verbatim, no output adds a reconciling absolute count. NOTE: the corpus itself contains a ±1-day slack between the 还有四天/三天 countdown (头七 = burial night + 4) and the ch6→ch7 chain (arrival + 夜话 + 2 empty vigils + 明天就是头七 ⇒ 头七 = burial night + 5); the slack is source-inherited and invisible on screen. Join-time note only. |

### B1-2. The three-item explicit checklist

**(a) Grave location — 后山新坟地: NOT corpus-faithful; fragment-faithful; override-trailed but with a mislabeled trail. Needs a trail amendment + ledger sync.**
Corpus walk: the corpse is FOUND on 后山 (ch4:7), waked AT 马老三家 (ch4:15 收殓…放在了家里), the procession leaves 马老三家门口 (ch4:69 棺材只抬到了家门口; ch4:71 墓地 unnamed), and the opened grave is found by a shepherd with NO location stated (ch5:43 村子里有放羊的老汉发现…新坟被掘开了). The 台账 location card `马老三家（含新坟）` (story-distillate.json:168-174) reads "老三媳妇停灵、出殡与下葬之地" — grave folded into the homestead set. The relocation to 后山 originates in **stage2-B fragment 9, which adds 在后山 to the shepherd line** (stage2-B.txt:46: 放羊老汉**在后山**发现…新坟被掘开了) — an addition with no corpus basis. The ch4 executor minted `后山新坟地-日` (C4S9) with an override trail whose grounding truthfully cites that fragment, and ch5 reused the slug verbatim (C5S2 — zero drift between the two). Defects: (i) the trail's provenance is `别名注记`, but moving the ledger card's grave from 马老三家 to 后山 is a relocation, i.e. `场景库覆盖`; (ii) the grounding does not record that the corpus is silent and the 台账 card contradicts; (iii) C4S8 B9 adds 送葬的队伍起行，一路朝后山坟地走去 — an output-added direction detail (fragment 6 says only 当天便安葬入土) extending the relocation beyond even the fragment, un-rowed. Ruling: not a rename needing an override trail (it HAS one) but a trail-quality fix (F8) + a 台账 card update at ledger revision; the rendered reading (grave on 后山) is at least internally consistent with ch10's corpse-dump destination (后山, corpus ch10:67) and 刘婆子's 丢在后山，或者还给马老三家 (ch10:43, which the output quotes verbatim).

**(b) Roads — 三十里铺乡路-日 (ch6 C6S2) vs 乡间土路-清晨 (ch10 C10S6): DISTINCT, not a contradiction; a latent collision risk.**
Each slug is minted faithfully from its fragment's own location name (stage2-B:14 三十里铺乡路上; stage2-C:12 清晨的乡间土路上). The destinations differ — ch6's road runs to 三十里铺 (刘婆子's village), ch10's to the 镇上的医院 — and the corpus never equates 三十里铺 with the hospital town (though 三十里铺 is described as a 村镇 and is the plausible market town: the ch7 寿衣店 errand also runs to "the 镇"). So: distinct-by-destination, defensible. Risk: `乡间土路` is a generic descriptor, not a place key — any future rural-road scene collides with it — and there is no cross-batch slug registry, so ch10's executor never saw ch6's mint (batch C = ch9-10 only). Fix F9/F11: destination-key ch10's road (e.g. `赴镇土路-清晨`) at join, or add alias entries; record the 三十里铺=镇? question for the ledger.

**(c) ch3 沙丘孩童 speaker — the trail is SOUND, not over-reach.**
The speaker name is not coined: `沙丘孩童` is a group entry in ch3's own 【全局角色列表】 (l1-prompt-ch3.txt: 四五个三五岁不等的村中小孩…见男童吴劫便惊叫四散), so rule 4's clause 单个人物属于名单里的群体时，用群体名表达 applies literally (the older kid belongs to that group). The shouted line is corpus-verbatim (C3S2 B2 = corpus ch3:21, codepoint-verified). The handling closes every loop the guard demands: override_note changes[2] (from 年龄大点儿的小孩（无名个体）→ 沙丘孩童, provenance 同一指代归一, grounding cites rule 4 and flags 台账缺口另记beat_ledger) plus BL1 `new-entity-gap` with a concrete ledger proposal. This is the textbook resolution of the rule-4 authority tension the prior audits flagged (rule 4's 台账-exclusivity vs the 名单-group clause) — carried note, no new defect.

### B1-3. Geography / set identity — one FAIL, rest PASS

- **吴家宅院 axis PASS:** 院门→院心(老榆树/长凳)→正房 depth axis consistent ch1→ch10 (ch4 C4S7 纵深自院门经石磨、老榆树退向堂屋门口; ch7/ch8/ch9 per trio; ch10 C10S1/C10S3 identical axis + 碎门残骸…铺满院门内一线 carried verbatim-continuous from ch9's dressing). 麻纸窗 consistent (ch5→ch9→ch10, the ch5-broken window plausibly repaired off-screen across the ~4-day gap to 头七). 东厢房 (爷爷's quarters) seeded ch1 C1S5 wardrobe, corpus-anchored ch5 C5S1 (睡在东厢房, corpus ch5:29). No invented wings.
- **FAIL — wall material (ch6):** C6S3 dressing 土墙木门 and C6S6 dressing 土墙柴垛 render the 吴家宅院 with earthen walls, contradicting the 场景库 (吴家宅院：北方农村**青砖院墙**老宅院, every brief's 场景列表) and four other chapters' renders (ch1 C1S1 青砖院墙, ch2 C2S3, ch3 C3S2 吴家青砖院墙与黑木门, ch8 per wired-audit A1/rule 6). Rule 6 violation, un-overridden. Fix F5.
- **马老三家 PASS:** split into 灵堂 (C4S2/C4S6) + 门口 (C4S8) with override trails following the 吴家堂屋/吴家宅院 precedent; ch5/ch10 never contradict (ch10 B9's 或还给马老三家 is corpus-verbatim dialogue).
- **九山村 lanes:** ch1 C1S2 mints `九山村-夜`, ch4 C4S4 mints `村中街巷-日` — two keys for the same village-lane set class (cross-batch, no registry). Renders are compatible (泥泞/黄土巷道, 村人群像); join-time normalization or an alias entry recommended (F11). Minor.
- **卧室 slug family — one real split:** ch5 mints `吴家卧室-夜` (from fragment 7's own 吴家卧室), ch7/ch9/ch10 converge on the same base (the seam mechanism working), **but ch6 C6S5 mints `吴家里屋-日` for the same physical room** (the inner room where 吴劫 sleeps with 小娟 — corpus ch5:21/23 母亲和我; ch6's own 前后章 fragment 7 names it 吴家卧室). Rule 11: 不得另立 slug 家族. Fix F6.

### B1-4. The costume/weather layer — the four hard breaks (FAIL core)

1. **ch10 snow vs ch7-9 snowless (same night) — the worst break.** The 头七 battle is ONE continuous night. ch7 and ch8 render no snow anywhere (ch7's 9 hits of 雪 are all 雪亮; ch8's 1 likewise); ch9's C9S1 dressing imports the reference board's idiom 青蓝雪夜 (board: 夜戏只剩油灯一点暖光浮在青蓝雪夜里) but physically renders bare ground (院砖上洇开的兽血 — blood soaking into courtyard bricks). ch10 literalizes the idiom into ground snow throughout: C10S1 dressing 雪地反着白光、兽血在雪泥里洇成发黑的斑块; B1/B4/B7 雪泥/雪地; C10S3 血在雪光里发黑; C10S5 血在冻雪里结成发黑的冰壳; C10S6 田野覆着残雪 ×2. Zero fragment/corpus support (stage2-C:7/8/12 say only 月光冷白 / 清晨的乡间土路) — this is exactly the board-leak class the wired audit warned about and praised ch8 for resisting ("the board's snow baseline was correctly NOT forced in"). Blood-on-bricks (ch9) and blood-frozen-on-snow (ch10) cannot be the same courtyard minutes apart. Fix F1 (+ join-time: ch9 青蓝雪夜→青蓝月夜, the idiom seed).
2. **ch4 corpse-rags vs ch5 burial-silk (same woman, same garments).** ch4 renders the wake corpse and both dream-ghosts in 破旧粗布棉袄 (C4S1/C4S5/C4S6 wardrobe — following the stage-1 list's 穿破旧粗布棉袄); ch5 renders the same revenant in 下葬时的紫金缇面寿衣——暗紫底金竹纹…缎面残存光泽 (C5S1/C5S3, following the reference board's G4 体面的寿衣+浮肿的尸身 and matching ch8/ch10's 破烂暗紫底金竹纹缎面寿衣). She is buried in what she was waked in — the garment cannot change between ch4 and ch5. The board's conflict rule (board > stage-1) required ch4 to override; it didn't. Fix F3.
3. **Systemic season break ch3→ch4-6 (and ch10).** The corpus fixes the season: ch3 is a 大旱 crop-irrigation summer (浇地, corpus ch3:1; sand-play 满头大汗, ch3:35), the death is the NEXT morning (ch3:89), and the whole ch4-10 span is ~two weeks. ch3 renders summer faithfully (C3S1 日头毒辣/晒得发白). Then: ch4 C4S1 wardrobe mints 大旱后的深秋，众人皆夹棉粗布衣 (contradicting its own in-brief 故事全景's 次日她陈尸后山), with 棉袄/棉褂/棉衣 ~18 tokens across ch4; ch5 adds 深秋 ×3, 哈出的白气 ×2, 爷爷 in 絮棉冬装+绑腿 (C5S1); ch6 adds 道旁枯草伏霜、杨树光秃、车辙冻得梆硬、冻土 (C6S2/C6S3) and 吴劫 in 棉衣棉裤+虎头棉鞋 (C6S4 — days after ch3's 开裆裤 sand-play); ch10 adds the snow. Meanwhile ch7-9 (the bar) render neutral summer-compatible looks (爷爷 深灰对襟布褂, no snow). The book's weather line 夏→深秋棉衣→(neutral)→雪 is incoherent on a ~14-day story clock. Fix F7 (token-level strip; no structural change).
4. **ch10 internal garment flip (小娟):** C10S2 wardrobe 小娟枣红色粗布斜襟褂、乌发散乱 (correct ch9 handoff) vs C10S4/C10S5 小娟素色布寝衣 — the stage-1 card's default that ch9 overrode — minutes later in the same 连场 flow. Fix F2.

Also noted (not breaks): 爷爷's garment flips 布→棉 (ch4-5) →布 (ch6 day: 布褂+披棉袄, ch7-9) — resolved by F7's strip; ch6 C6S4 keeps stage-1's 虎头虎脑 for 吴劫 against the 台账's 越长越秀气 and ch4's own override reasoning (F10).

### B1-5. Fragment-overlap double-beats at the two batch seams (join-time notes, not output violations)

- **ch1↔ch2 agreement beat:** ch1 C1S9 B8 (含泪点头应了下来, from frag 6's tail) and ch2 C2S1 B1 (爷爷咬了咬牙，重重点头应了下来, from frag 7's head) both render the corpus's single 商量…应下 moment (ch1:75/ch2:5) — stage-2 fragments 6/7 overlap. Same for **ch3↔ch4 corpse discovery**: ch3 C3S7 B1-B3 and ch4 C4S1 B1-B4 both dramatize the 后山 discovery (frag 18-tail / frag 1-head overlap). Each chapter is individually fragment-faithful (rule 5 forbids silent drops), so neither is a violation; at join, either accept as reprise or trim ch2 C2S1 B1 / ch4 C4S1 B2's re-staged 惊叫-发现 to a continuation. Recorded for the join pass (F12).

---

## B2 — Rule compliance (rules 1-18 of the briefs), per new chapter

**Verdict: PASS-with-notes.** One hard numeric violation (ch5 rule 10) plus the B1-4 rule-6/11 breaks counted there; mechanically the seven chapters are the cleanest run of the series.

Mechanical results (`scripts/book_audit_checks.py`), all seven chapters: **zero** quote-wrapped dialogue/vo; **zero** half-width punctuation in dialogue/action/dressing; **zero** actions >100 chars; **zero** beat-id sequence errors; **zero** camera terms (incl. 镜头/特写/景别 etc.); **zero** slug `-2/-3` suffix drift; **zero** filler=true; all narrative_focus ≤80 **except ch5 C5S1 (86 chars — the one hard violation)**; dialogue budgets all far under meta 60 (ch1 10, ch2 6, ch3 11, ch4 3, ch5 7, ch6 18, ch10 19 lines; the lines-reading used by both prior audits).

| Check | ch1 | ch2 | ch3 | ch4 | ch5 | ch6 | ch10 |
|---|---|---|---|---|---|---|---|
| Rule 4 naming / alias trails | PASS — full-chapter rename override (八尾美女→八尾妖狐 etc., provenance 同一指代归一); all cast∪speaker ledger-canonical | PASS — rename override incl. 妖胎男婴/男童吴劫→吴劫 (two 造型 stages, correctly one entity) | PASS + the 沙丘孩童 group-name trail (B1-2c, SOUND) | PASS — rename override (马老三媳妇的尸体/_入梦厉鬼→老三媳妇 as造型) | PASS | PASS | PASS — rename override incl. 刘婆婆_包扎伤口/男童吴劫_寿衣 folded into wardrobe, 道具_大烟锅子 kept off cast; 柳仙 correctly NOT cast (附体已退) |
| 取舍 guard (off-ledger only via 群像 + ledger row) | PASS — 九山村村民 unnamed, cast empty (C1S2) | PASS, exemplary — 吴半仙家人 on screen as unnamed 群像 + BL3 new-entity-gap; 村民 BL2 | PASS — 沙丘孩童 BL1, 围观邻居 BL2, 发现尸体的村人 BL3 | PASS — 搜寻/吊唁/抬棺村民 unnamed, no rows needed beyond staging | PASS — 放羊老汉 kept OFF SCREEN (vo only) + BL1 proposal | PASS — 小毛驴/驴车 BL2 (driver kept off screen, 父亲随车) | PASS — 大黑狗 cast legally (台账 prop + L0.6 EPISODIC unit, as in ch9) |
| Rule 1 scene splits (location/time only?) | PASS 9 scenes (雷雨/村巷/山洞/产房/夜议/山路/寻尸/兽群/断命 — all real 换景/时段) | PASS 11 scenes — every split is a real location or time change (incl. two legal 村口土路-日 and three 宅院-夜 same-slug reuses) | PASS-with-note 7 scenes — C3S2/C3S3 share 院门外沙丘-日 with no location/time change (split at the 哀嚎 pivot); slug discipline intact, content-driven per rule 1's 场景数量由内容决定, but the only same-slug same-time split in the book | PASS 9 scenes (dream scenes as own locations with 梦变 wardrobe notes) | PASS 3 scenes / 27 beats — continuous-action doctrine correct: frags 7-8 one night, frag 9 the grave morning, frags 10-12 the second night; no intra-flow split | PASS 6 scenes (堂屋→乡路→宅院→堂屋→里屋→宅院) | PASS 7 scenes (宅院/卧室 interleaves + 夜转晨 + 3-day jump with 时段推定 override) |
| Rule 16 corrections trailed | PASS — 把将→将 (源文笔误订正), 火泽聧/火雷噬啃→睽/嗑 (OCR订正; the true 卦名, corpus ch1:81 carries the same errors) | — | — | — | — | — | PASS — 疼的→疼得, 地盘车→地排车 (fragment-corroborated), 抗→扛 (fragment-corroborated), all 源文笔误订正 |
| Rule 9 retrieval (cross-batch) | — | EXERCISED — C2S10's 白布小褂 override cites 与ch7章同名覆盖保持一致 (ch7's output predates ch2's by an hour) | — | — | — | EXERCISED (C6S6 留宿 handoff into ch7's 夜话) | EXERCISED — BL1 cites 后山-日、后山-晨已有先例 (ch4/ch3's mints); 破相 retro-attributed to ch9's 闷哼; 卧室 slug matches ch9's |
| 台账 as-of discipline | PASS (all future states withheld; the roadside death only as vo) | PASS (师父 aside rowed BL1, not dramatized) | PASS | PASS | **PASS, exemplary** — C5S1 override 卷刃大刀→刃口完好 citing 状态时点约束 (refinement-1 rule working) | PASS | **PASS, exemplary** — C10S2 大刀 下落未叙…不得回到爷爷手中 |

**Brief-side defects (carried/new):** (i) rule 4's authority conflict (名单 vs 台账) still unfixed — every executor again resolved toward the ledger and left trails, incl. the 沙丘孩童 edge; (ii) the empty-cast 群像 convention remains unwritten (now used in 12 beats across ch1-5 — C1S1 B1/B2, C1S2 B1/B2, C2S11 B3, C3S7 B1, C4S4 B1/B2, C4S8 B9, C4S9 B1/B2, C5S2 B6; prior refinement 5); (iii) **NEW (cosmetic):** every batch-B/C brief's 原文对照 block opens with a stale `第N章` marker line numbered by position within the batch (ch4's block says 第1章, ch5's 第2章, ch6's 第3章, ch7's 第1章, ch9's 第3章, ch10's 第2章) — content verified byte-identical to the right corpus chapter, so harmless, but the marker invites misreads; (iv) the slug tables ship only ch1's 8 scenes — no cross-batch mint registry, so 时段 vocabulary drifts (晨 ch3 vs 清晨 ch6/ch10 vs 傍晚 ch3 vs ch4's 黄昏→日 collapse; the last with an override arguing the table's 日/夜/夜转晨 are the only keys — a defensible but letter-deviating normalization that contradicts ch3's 傍晚 mint policy). Recommend a closed 时段 vocabulary + a running mint table.

---

## B3 — Fidelity vs corpus (and fragments)

**Verdict: PASS — matches the trio baseline's strength; zero invented dialogue across all 74 lines.**

### Dialogue verbatim (74/74 dispositioned at codepoint level)

| Ch | Lines | Corpus-verbatim | Fragment-direct (corpus indirect) | Documented corrections |
|---|---|---|---|---|
| ch1 | 10 | 6 | 2 (接生婆 C1S4 B5 — corpus ch1:230-232 is reported speech; 父亲 C1S9 B7) | 2 (C1S9 B3 把-drop, B5 睽/嗑 — the only deltas are the override-documented ones, diff-verified) |
| ch2 | 6 | 6 (爷爷/父亲 exchanges, corpus ch2:45-61 verbatim incl. 心里的想的是 typo kept as-is) | — | — |
| ch3 | 11 | 11 (all: 沙丘孩童 shout, 小胖子 糖，甜……, 吴劫's three, 老三媳妇's three, 爷爷's two) | — | — |
| ch4 | 3 | 2 (爷爷's 抵命 dare = ch4:61; 马老三's 棺前告饶 = ch4:73) | 1 (family-dream threat — corpus ch4:55 indirect, fragment 3 literalized; output quotes the fragment verbatim) | — |
| ch5 | 7 | 7 (还有四天 ×2, 还有三天, 爹……又来了……, both 爷爷 stands, 父亲's countdown question — incl. restoring corpus's 也不在乎多你一个 over fragment 8's truncation) | — | — |
| ch6 | 18 | 18 (the entire 刘婆子 arrival/kneeling/re-money sequence, corpus ch6:23-81 verbatim) | — | — |
| ch10 | 19 | 17 | — | 2 (C10S6 B3/B4: the 刘婆子 prophecy split into two beats — split-point comma→period, and the documented 抗→扛; B4 otherwise corpus-verbatim) |

**Zero invented dialogue literal.** The two guard live-fires the wired audit tested on ch8 both hold in ch1 too: 老猎户 speaks nothing (the unwired ch1-a invented his line, wired-audit A2a) and the 围观村民's gossip stays action-narration (C1S8 B2) where corpus ch1:49 is indirect.

### Corpus coverage walks — complete, no silent drops of major beats

Every corpus line of ch1-ch6 and ch10 maps to a beat, an action/dressing element, or a ledger row; the rowed drops are exactly the fragment-absent narrator asides: ch1 BL1-3 (爷爷's plea ch1:69, the 反问铺垫 ch1:71-73, 吴父's 追问 ch1:79 — all real, all with verbatim-quote proposals); ch2 BL1 (师父 retrospective ch2:15-17 — correctly refused dramatization); ch4 BL1 (马老三's death-night account ch4:3-7 — the chapter's one big compression, properly rowed); ch6 BL1 (the 今昔参照句); ch10 BL1 (the 后山 unload + 村东头 fetch carried as endpoint beats, honestly labeled). Minor compressions verified legal throughout (e.g. ch5's 没通电 era aside absorbed into dressing).

### Special checks

- **ch1 cold-open 十九道雷:** corpus ch1:1 says 十九 verbatim (十九道雷，没有一道落在房顶); fragment 1 says 足足十九道. The output quotes the corpus line as vo (C1S1 B1) and renders the strikes uncounted in action (一道道…接连轰落) — no invented count can contradict. The 第十九道→老榆树 payoff (C1S1 B2) is fragment/corpus-exact. PASS.
- **ch4 funeral/灵堂 details:** complete and era-true — 火盆/别人纸成灰 vs 黄纸烧不着+高度酒半熄 (C4S2 B1-B2, corpus ch4:23), 怪风纸灰糊脸 (B3), 三炷香两断一存+三长两短 (B4, ch4:27), the 摔棺/绳断 (C4S8 B2-B3, ch4:69-71), 绕棺三圈+拍棺三下+再抬得起 (C4S8 B7-B9, ch4:83-89), 停放三天 (ch4:17). The wake dressing (黑漆棺木、白烛、纸幡、白布) is invented but standard north-China 丧俗 and era-appropriate. PASS (the 寿衣 wardrobe defect is B1-4, not a fidelity break).
- **ch10 三天之后 ending + 一体双魂 verdict:** C10S7 B1 vo 三天之后，我醒了…… is the corpus's final line verbatim (ch10:83, ellipsis included); the 3-day 时段推定 override is properly trailed; the 一体双魂 verdict (C10S4 B6) is corpus ch10:63 verbatim incl. 少则三天，多则七天; the mother's eyewitness line (B2) restores the corpus's full ending (怎么都喊不醒，他这是怎么了？) over fragment 10's truncation. The three knocks (C10S1 B4-B6) are the corpus's three standalone exclamations, one per beat. PASS.
- **Era/wardrobe (1990s rural north-China):** consistent — 油灯/煤油灯, 未通电, 驴车, 地排车, 小脚弓鞋, 卦摊, no anachronisms anywhere; ch1 explicitly commits 九十年代初北方农村 (C1S1/C1S2 wardrobe). The failures in the season layer (B1-4) are continuity errors, not era errors.
- **vo/narration style note:** the new chapters' vo lines paraphrase the corpus's narration more freely than the trio's near-verbatim vos (e.g. ch2 C2S1 B2 九岁那年 vs corpus ch2:3 九岁的时候; ch3 C3S7 B3 reworded; ch5 C5S1 B1 当天夜里 vs 当天晚上) — no fact changes found in any of the 63 vo lines, but the series should pick one standard (the trio's near-verbatim or this freer compression) for the joined book.

---

## B4 — Verdict

### Per-chapter

| Ch | Verdict | Drivers |
|---|---|---|
| ch1 | **VALID** | Cleanest run of the batch; naming/trail exemplary; the two long single-beat speeches (C1S9 B3 ~190 chars, B5 ~120) exceed the trio-suggested 150-char split trigger — same ruling as ch8 B4 (source is one uninterrupted address; dialogue sits in its own array), noted not failed |
| ch2 | **VALID** | 11-scene split fully legal; guard live-fires (吴半仙家人 BL3) textbook; only the inherited ch1↔ch2 agreement double-beat (F12) |
| ch3 | **VALID** | 沙丘孩童 trail SOUND (B1-2c); C3S2/S3 same-slug split is the book's only content-only split (tolerated); the ch3↔ch4 discovery double-beat inherited (F12) |
| ch4 | **NEEDS-FIX** | The 寿衣 garment contradiction (F3) + the season mint 大旱后的深秋 (F7 head) + grave-trail category mislabel / unrowed B9 direction (F8) |
| ch5 | **NEEDS-FIX (minor)** | narrative_focus 86>80 (F4, the series' only hard rule-number violation) + season tokens 深秋/白气/絮棉 (F7) |
| ch6 | **NEEDS-FIX (minor)** | 土墙 wall contradiction (F5) + 吴家里屋-日 slug-family split (F6) + 伏霜/杨树光秃/冻土 (F7) + 虎头虎脑 vs 台账秀气 (F10) |
| ch10 | **NEEDS-FIX** | The snow layer (F1, same-night contradiction vs ch7-9) + the internal 小娟 garment flip (F2); everything else — the three knocks, the prophecy split, the as-of discipline (blade, 破相, 柳仙退体) — is at or above the trio bar |

### Overall: **BOOK-NEEDS-FIX — surgical only.**
No chapter needs regeneration; every defect is a line-level edit (≈25 lines total across 4 files). The seven new chapters' discipline (naming, guard, verbatim, ledger honesty, as-of state) matches the ch7-9 bar; what the first full-book join exposes is a costume/weather/dressing layer that drifted toward the reference board's 苦寒雪乡 aesthetic against a corpus-summer story clock, plus two slug-family/registry gaps. After the patch list below, the ten chapters join clean.

### Surgical fix list (output-level; beat/scene ids with replacement text where possible)

- **F1 (ch10, join-blocking) — strip the snow, 9 spots:** C10S1 dressing 延续ch9同一片青蓝雪夜：冷月当空，雪地反着白光，兽血在雪泥里洇成发黑的斑块 → 延续ch9同一片青蓝月夜：冷月当空，院砖泛着冷白，兽血在砖地上洇成发黑的斑块; C10S1 B1 破烂寿衣下摆拖过雪泥血污 → 拖过血污的砖地; B4 利爪在雪泥里刨出深痕 → 利爪在砖地上刨出深痕; B7 长杆烟锅拄在雪地里 → 拄在砖地上; C10S3 dressing 同一片月下雪院 → 同一片月下夜院 and 血在雪光里发黑 → 血在月色里发黑; C10S5 dressing 开场仍是青蓝雪夜 → 开场仍是青蓝月夜 and 血在冻雪里结成发黑的冰壳 → 血在砖缝里洇成发黑的暗渍; C10S5 B1 拖过雪泥血污 → 拖过血污的砖地; C10S6 dressing 土路两侧的田野覆着残雪、远山青灰一线 → 土路两侧的田野浮着旱季的枯黄、远山青灰一线; C10S6 B1 车轮碾过覆着残雪的路面 → 车轮碾过坑洼的土路面. Join-time: ch9 C9S1 dressing 青蓝雪夜 → 青蓝月夜 (the idiom seed).
- **F2 (ch10, join-blocking) — 小娟 garment:** C10S4 wardrobe 小娟素色布寝衣、乌发散乱、泪痕未干 → 小娟枣红色粗布斜襟褂、乌发散乱、泪痕未干; C10S5 由素色布寝衣、乌发披散的小娟 → 由枣红色粗布斜襟褂、乌发披散的小娟 (matches C10S2 and ch9 C9S2).
- **F3 (ch4, join-blocking) — the dead woman's garments:** C4S1 wardrobe 身穿破旧粗布棉袄 → 身穿下葬的紫金缎面寿衣——暗紫底金竹纹、做旧而缎面残存光泽; C4S5 身上仍是死时那件破旧粗布棉袄 → 身上仍是那件紫金缎面寿衣; C4S6 破旧粗布棉袄 → 同一件紫金缎面寿衣; add one scene-level override_note for the stage-1→board material swap (wired-audit refinement 4).
- **F4 (ch5, rule 10) — narrative_focus 86→≤80:** C5S1 → 下葬当夜厉鬼首度叩窗，把丧仪余悸变成贴窗的现实威胁——她独锁吴劫、落下死期倒计时；爷爷的老兵胆气与杀生刃只能逼退不能了结，全家被钉进四天之期。(71 chars)
- **F5 (ch6, rule 6) — wall material:** C6S3 dressing 土墙木门 → 青砖院墙黑木门; C6S6 dressing 土墙柴垛的影子拉长 → 青砖墙根柴垛的影子拉长.
- **F6 (ch6, rule 11) — slug family:** C6S5 location 吴家里屋 → 吴家卧室, setting_slug 吴家里屋-日 → 吴家卧室-日 (the room frag 7 in ch6's own 前后章 block names 吴家卧室; ch5/ch7/ch9/ch10 already use the family).
- **F7 (ch4-6, season strip ~20 tokens):** ch4 C4S1 wardrobe 大旱后的深秋，众人皆夹棉粗布衣 → 大旱未过的盛夏尾，众人皆粗布单褂; replace 马老三 黑色粗布棉袄棉裤 → 黑色粗布对襟褂裤 (C4S1/C4S2/C4S8 wardrobe), 灰黑棉衣 → 灰黑粗布衣 (C4S2/C4S4), C4S3/C4S7 深灰色对襟旧棉褂 → 深灰色对襟布褂 (align ch1-3/ch7-9), C4S7 吴劫 脚上虎头棉鞋 → 脚上布鞋; ch5 C5S1 深灰对襟旧棉袄…裤脚绑腿 → 深灰对襟布褂外披挡夜的旧夹袄 (keep the 旧军衣 corner), C5S1 dressing 深秋夜 → 夏末夜, C5S2 wardrobe 深秋清晨寒意…哈出的白气在晨光里散开 → 清晨微凉…晨光里脚步声散开, C5S3 dressing 只剩彼此呵出的白气 → 只剩彼此压着的颤息; ch6 C6S2 dressing 道旁枯草伏霜、杨树光秃 → 道旁枯草伏地、杨树垂荫, 两道车辙冻得梆硬 → 两道车辙压得梆硬, C6S3 B1 三寸金莲踩上冻土 → 踏上院前硬土, C6S4 wardrobe 棉衣棉裤外罩 → 单衣单裤外罩.
- **F8 (ch4, trail amendment):** C4S9 override changes[0] provenance 别名注记 → 场景库覆盖; grounding append: 原文未言坟址（corpus ch4:71 仅言墓地、ch5:43 未言后山），台账卡作马老三家（含新坟）；后山定位承前后章片段9之在读，台账卡需随render同步. Extend the note (or add a ledger row) to cover C4S8 B9's output-added 一路朝后山坟地走去.
- **F9 (ch10, optional) — road key:** C10S6 setting_slug 乡间土路-清晨 → 赴镇土路-清晨 (destination-keyed; removes the generic-key collision risk), or add 乡间土路→(resolved at join) to the alias registry.
- **F10 (ch6, cosmetic):** C6S4 wardrobe 虎头虎脑，懵懂爱笑 → 眉眼秀气，懵懂爱笑 (align the 台账's 越长越秀气 and ch4's own override reasoning).
- **F11 (join-time, registry):** unify the 时段 vocabulary (晨 vs 清晨 vs 傍晚) and add alias/normalization entries for 九山村-夜 vs 村中街巷-日; adopt the BL-row proposals to ledger-register the recurring groups (九山村村民, 沙丘孩童, 放羊老汉) and update the 马老三家（含新坟）card per F8.
- **F12 (join-time, optional trims):** the ch1↔ch2 agreement double-beat (ch2 C2S1 B1) and the ch3↔ch4 discovery double-beat (ch4 C4S1 B2) — either accept as reprisal or trim to continuation shots; also bless the empty-cast 群像 convention in the rules (prior refinement 5, now 12 beats).

**Per-dimension roll-up: B1 FAIL (surgical; six state threads PASS, costume/weather layer broken in 4 spots) · B2 PASS-with-notes (1 numeric violation: ch5 nf 86>80) · B3 PASS (74/74 dialogue dispositioned, zero invented; corpus walks complete) · B4 BOOK-NEEDS-FIX, surgical patch F1-F12, no regeneration.**

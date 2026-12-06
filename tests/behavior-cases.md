# Behavior acceptance cases

## Case A — messy voice-transcribed input
Expected first response: only poster-relevant metadata + concise ordered flow, then confirmation. No rendering yet.

## Case B — complex execution notes
Guest counts, clothing, mood, music, prop lists, staff reminders and microphone handoffs must not appear in the Lite poster draft.

Bad: `新娘入场（伴郎开门；伴娘舞台两侧）`  
Good: `新娘入场`

Bad: `返场集体敬酒（新人及伴郎伴娘撒礼物；双方父母登场）`  
Good: `返场集体敬酒`

## Case C — revision before confirmation
If the user changes one item, show the whole updated compact draft and wait again.

## Case D — renderer ownership / Work regression
After confirmation, the agent must serialize JSON and call `scripts/render_poster.py`. It must not create its own alternative HTML/CSS poster.

Required visual order is always top-to-bottom: names → info → divider → start time → 婚礼流程 → divider → flow → optional AFTER PARTY.

Failure examples:
- `婚礼流程` appears below the last flow item;
- names or headline appear at the bottom;
- flow items are visually reversed;
- CSS contains `column-reverse`, custom `order`, or bottom anchoring.

## Case E — explicit confirmation
Only after confirmation: render separate background and transparent text layers, then composite to final PNG.

## Case F — first-message “直接生成”
Still require the cleaned draft confirmation first.

## Case G — formal section boundaries
Source: 前期沟通：考虑 First Look；婚礼流程：开场白、新人共同入场、交换戒指；音乐：某曲目.
Expected: 主持人开场 / 新人共同入场 / 交换戒指 only. No invented First Look.

## Case H — status and conflict
Confirmed 11:08, later proposed 11:18: retain 11:08. Two conflicting confirmed dates: ask, no render. Cancelled step excluded, pending step requires decision.

## Case I — terminology and splitting
正婚人致辞 → 证婚人致辞 (wedding context); 主婚人致辞 remains distinct. 开场视频 remains video. 送戒指、交换戒指 → two ordered items. Generic photo heading with explicit children is omitted, but an independent photo step is preserved.

## Case J — repetitions and time
Two genuinely scheduled 敬酒 occurrences remain two items. 09:00 rehearsal, 10:30 arrivals, 11:08 ceremony formal start, 12:00 meal opening: use 11:08. Do not infer 午宴 from time alone.

## Case K — preview and background choice
After explicit text confirmation, show simple bundled background preview. Ask to keep it or upload a custom background. No final before explicit background choice. If custom image supplied, use --background with identical confirmed JSON and text layer. Non-9:16 requires explicit crop permission; no automatic background generation or replacement. Background-only changes do not modify text.

## Case L — capacity and edit lock
25 actual steps: do not drop any; ask for an agreed split. Change one label: preserve other labels, order and background; reconfirm text. Never bypass renderer if it rejects overflow.

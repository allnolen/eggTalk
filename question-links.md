# 蛋語食光你可能想知道關聯清單

更新日期：2026-07-11

用途：保存文章內或側欄「你可能想知道」的問題式關聯。這份清單管理的是讀者下一個自然疑問，不等同於完整文章的延伸閱讀。

維護原則：
- 每篇文章建議 2 到 4 題。
- 問題文字要口語、明確、可點擊。
- `target_type` 可使用：`article`、`faq`、`homepage-card`、`planned-topic`。
- 若問題連到完整文章，`target_id` 應對應 `content-inventory.md` 的文章 ID。

| question_id | source_id | question_text | target_type | target_id | relationship_reason | display_order | status |
|---|---|---|---|---|---|---:|---|
| q-storage-fridge-position | storage-003 | 雞蛋要放冰箱哪裡？ | article | storage-001 | 洗不洗之後，讀者通常會接著問冷藏位置與保存方式。 | 1 | published |
| q-storage-freshness-check | storage-003 | 怎麼看雞蛋新鮮？ | article | storage-004 | 清洗、保存與新鮮度判斷高度相關。 | 2 | published |
| q-storage-wash-before-fridge | storage-001 | 雞蛋買回家要不要洗？ | article | storage-003 | 決定冷藏位置後，讀者常會追問放冰箱前需不需要清洗。 | 1 | published |
| q-storage-freshness-after-fridge | storage-001 | 怎麼看雞蛋新鮮？ | article | storage-004 | 冷藏多久與新鮮度判斷是下一個自然疑問。 | 2 | published |
| q-storage-fridge-after-freshness | storage-004 | 雞蛋要放冰箱哪裡？ | article | storage-001 | 判斷新鮮度後，讀者會想知道如何延緩品質下降。 | 1 | published |
| q-storage-wash-after-freshness | storage-004 | 雞蛋買回家要不要洗？ | article | storage-003 | 浮水或外殼檢查後，常會接到清潔時機問題。 | 2 | published |
| q-storage-freshness-after-buying | storage-005 | 怎麼看雞蛋新鮮？ | article | storage-004 | 採買後需要判斷使用順序與新鮮度。 | 1 | published |
| q-storage-fridge-after-buying | storage-005 | 雞蛋要放冰箱哪裡？ | article | storage-001 | 買回家後的下一步是保存位置。 | 2 | published |
| q-cooking-egg-count | cooking-002 | 一天可以吃幾顆蛋？ | article | safety-002 | 早餐補蛋白質後，讀者常會問每天吃蛋份量。 | 1 | published |
| q-cooking-buying | cooking-002 | 第一次買蛋怎麼挑？ | article | storage-005 | 早餐規劃需要回到採買與用途。 | 2 | published |
| q-safety-breakfast | safety-002 | 早餐怎麼補蛋白質？ | article | cooking-002 | 攝取量判斷要回到日常餐盤搭配。 | 1 | published |
| q-safety-freshness | safety-002 | 怎麼看雞蛋新鮮？ | article | storage-004 | 營養安全也包含新鮮度與食安判斷。 | 2 | published |

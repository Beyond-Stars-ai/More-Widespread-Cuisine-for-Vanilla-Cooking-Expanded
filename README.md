# More Widespread Cuisine for Vanilla Cooking Expanded（料理更广泛的使用）

给原版热食增加「（料理）」版本：把原版烹饪配方复制一份，**只额外加调味剂**（每份 1 个；x4 批量 4 个），产出「简单食物（料理）」等新餐食。
其他数值（营养、心情、工时、市场价、技能要求、原料需求）与对应原配方完全一致。

## 需要
- RimWorld 1.6 / 1.7
- Vanilla Expanded Framework（`OskarPotocki.VanillaFactionsExpanded.Core`）
- Vanilla Cooking Expanded（`VanillaExpanded.VCookE`）—— 提供 `VCE_Condiments` 类与调味剂物品

## 包含
8 种料理（ThingDef）：
- 简单食物（料理） `Cuisine_MealSimple`
- 精致食物（料理） `Cuisine_MealFine`
- 素食精致食物（料理） `Cuisine_MealFine_Veg`
- 肉食精致食物（料理） `Cuisine_MealFine_Meat`
- 奢侈食物（料理） `Cuisine_MealLavish`
- 素食奢侈食物（料理） `Cuisine_MealLavish_Veg`
- 肉食奢侈食物（料理） `Cuisine_MealLavish_Meat`
- 包装生存食品（料理） `Cuisine_MealSurvivalPack`

16 条配方：以上 8 种各 1 条单份 + 1 条 x4 批量（`Cuisine_CookMeal*`）。
已加入 ElectricStove / FueledStove / Campfire（篝火只加了简单食物两条）。

## 原理
- 配方 `<ingredients>` 里加了 `VCE_Condiments`（任意调味剂，1 个/份）；
- `ingredientValueGetterClass` 用 VEF 的 `VEF.Cooking.IngredientValueGetter_NutritionWithExtraIngredient`，让调味剂按 1 件 = 1 单位计；
- 餐食保留 `CompIngredients`（及原 `tasteThought`、营养等），所以吃掉时通过原版 `specialThoughtAsIngredient` 触发调味剂 12 小时思想/效果。

## 中文描述（DefInjected）
餐食 ThingDef 的描述保留英文原文；中文翻译放在
`Languages/ChineseSimplified/DefInjected/ThingDef/Cuisine_Meals.xml`（8 条 `<Cuisine_MealX.description>`）。
需要游戏语言为简体中文才会加载该语言目录（如果中文语言包的目录名不同，改文件夹名或告诉我改成直写 def）。

## 调味剂计数：按“件”，不是按“营养”
- 配方里调味剂一行是 `<count>4</count>`（×4 批量）/ `<count>1</count>`（单份），单位来自
  VEF 的 `IngredientValueGetter_NutritionWithExtraIngredient`：带 `Condiments` 标签的调味剂 **每件 = 1 单位**。
- 所以：单份 = **1 个调味剂**，×4 = **4 个调味剂**（1 个/份）；并不是 4 点营养。
- 界面上的 `4x 营养 (调料)` 只是 `IngredientValueGetter_Nutrition.BillRequirementsDescription()` 的固定文本
  （`count + "x 营养" + " (调料)"`），VEF 没有重写这句；VCE 的 Gourmet 也是这么显示。功能上按件消耗。

## 安装
把整个 `CuisineMeals` 文件夹放到 `RimWorld/Mods/` 下（已放好），进游戏 Mod 列表勾选「料理补丁 Cuisine Meals」。
放在 Vanilla Cooking Expanded 之后（已写 `loadAfter`，加载顺序会自动排）。

## 说明
- 没改原版任何配方；普通餐食照旧。
- 没包括 VCE 自有的烘焙/烤架/汤/甜点分级菜（可以以后再按同法扩）。
- 没包括其他 mod 的炉灶（它们若有自己的 recipes 列表，可再补 patch）。
- 因为餐食 defName 不同，VFVE 的食品多样性会把它当作一种新菜。

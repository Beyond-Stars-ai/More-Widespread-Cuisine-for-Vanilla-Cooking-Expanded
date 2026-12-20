# More Widespread Cuisine for Vanilla Cooking Expanded（料理更广泛的使用）

给熟食增加「（料理）」版本：把对应烹饪配方复制一份，**只额外加调味剂**（每份 1 个），产出「简单食物（料理）」「简单面点（料理）」等新餐食。
其他数值（营养、心情、工时、市场价、技能要求、原料需求）与对应原配方完全一致。

**前置 mod：Vanilla Cooking Expanded（`VanillaExpanded.VCookE`）** —— 调味剂、`VCE_Condiments` 类、面粉 `VCE_Flour`、料理用电汤锅与相关贴图都由它提供；同时需要 Vanilla Expanded Framework（VEF）。
GitHub 源码与更新记录：<https://github.com/Beyond-Stars-ai/More-Widespread-Cuisine-for-Vanilla-Cooking-Expanded>


## 需要
- RimWorld 1.6 / 1.7
- **Vanilla Cooking Expanded**（工坊 2134308519，`VanillaExpanded.VCookE`）
- Vanilla Expanded Framework（`OskarPotocki.VanillaFactionsExpanded.Core`）

只做原版 VCE 本体的内容，不包含 Bakery、Fishing、Plants Expanded 等子扩展或跨 mod 内容。

## 包含

### 1. 原版餐食的料理版（7 种，14 条配方）
- 简单食物（料理） `Cuisine_MealSimple`
- 精致食物（料理） `Cuisine_MealFine`
- 素食精致食物（料理） `Cuisine_MealFine_Veg`
- 肉食精致食物（料理） `Cuisine_MealFine_Meat`
- 奢侈食物（料理） `Cuisine_MealLavish`
- 素食奢侈食物（料理） `Cuisine_MealLavish_Veg`
- 肉食奢侈食物（料理） `Cuisine_MealLavish_Meat`

以上各 1 条单份 + 1 条 ×4 批量配方（`Cuisine_CookMeal*`），加入 ElectricStove / FueledStove（简单食物另外加入 Campfire）。
**包装生存食品不做料理版**（v1.1.0 已移除 `Cuisine_MealSurvivalPack` 与对应两条配方）。

### 2. VCE 原版新增餐食的料理版（9 种，15 条配方 + 3 条电汤锅加工）

| 类别 | 料理（单份 / 批量） | 配方 | 额外调味剂 |
|---|---|---|---|
| 烘焙（电/燃料炉灶） | 简单面点（料理） `Cuisine_SimpleBake` | `Cuisine_CookBakeSimple` / `Cuisine_CookBakeSimpleBulk`（×2 / ×8） | 2 / 8 |
| | 精致面点（料理） `Cuisine_FineBake` | `Cuisine_CookBakeFine` / `Cuisine_CookBakeFineBulk`（×2 / ×8） | 2 / 8 |
| | 奢侈面点（料理） `Cuisine_LavishBake` | `Cuisine_CookBakeLavish` / `Cuisine_CookBakeLavishBulk`（×2 / ×8） | 2 / 8 |
| 烤肉（VCE 烤架） | 简单烤肉（料理） `Cuisine_SimpleGrill` | `Cuisine_CookGrillSimple` / `Cuisine_CookGrillSimpleBulk`（1 / ×4） | 1 / 4 |
| | 精致烤肉（料理） `Cuisine_FineGrill` | `Cuisine_CookGrillFine` / `Cuisine_CookGrillFineBulk`（1 / ×4） | 1 / 4 |
| | 奢侈烤肉（料理） `Cuisine_LavishGrill` | `Cuisine_CookGrillLavish` / `Cuisine_CookGrillLavishBulk`（1 / ×4） | 1 / 4 |
| 汤（炉灶做汤料 → 电汤锅） | 简单汤食（料理） `Cuisine_CookedSoupSimple` | 汤料 `Cuisine_UncookedSoupSimple`；配方 `Cuisine_CookSoupSimple`；加工 `Cuisine_SimpleSoupRecipe` | 10 / 锅（出 10 份） |
| | 精致汤食（料理） `Cuisine_CookedSoupFine` | 汤料 `Cuisine_UncookedSoupFine`；配方 `Cuisine_CookSoupFine`；加工 `Cuisine_FineSoupRecipe` | 10 / 锅（出 10 份） |
| | 奢侈汤食（料理） `Cuisine_CookedSoupLavish` | 汤料 `Cuisine_UncookedSoupLavish`；配方 `Cuisine_CookSoupLavish`；加工 `Cuisine_LavishSoupRecipe` | 10 / 锅（出 10 份） |

补充：
- 料理烤肉有对应的冷冻形态：`Cuisine_RuinedSimpleGrill` / `Cuisine_RuinedFineGrill` / `Cuisine_RuinedLavishGrill`（配方里不直接产出，由原烤肉冷冻转化，VEF 会把原料列表带过去）。
- 汤沿用 VCE 的两段流程：炉灶制作料理汤料 → 放入 VCE 电汤锅（`VCE_ElectricPot`）选择料理加工，1 份汤料炖成 10 份料理汤食。只有料理汤料能走这三条新加工；原版汤料流程不变。
- VCE 的 **Gourmet（豪华）档**（Gourmet meal / bake / grill / soup / dessert）本来就要消耗调味剂，不再重复做料理版。
- 甜点不做料理版：VCE 甜点是 `ResourceBase` + `FoodMeals` 的社交药物/娱乐类食物，不走普通正餐料理这一套；不纳入本补丁。
- 油炸小吃、奶酪、罐头、面粉、调味剂是原料/中间品或零食，本批不做料理版。

## 原理
- 配方 `<ingredients>` 末尾加一项 `VCE_Condiments`（任意调味剂），`count` = 每份 1 个 × 产出份数。
- `ingredientValueGetterClass` 用 VEF 的 `VEF.Cooking.IngredientValueGetter_NutritionWithExtraIngredient`，让调味剂按 **1 件 = 1 单位**计，而不是按营养值。
- 餐食保留 `CompIngredients`（及原 `tasteThought`、营养、药物/成瘾组件等），吃掉时通过原版 `specialThoughtAsIngredient` 触发调味剂效果。
- 新增餐食的 ThingDef 从 VCE 对应餐食完整复制，只改 defName、label（追加 `(cuisine)`）和烤肉冷冻目标；其他数值与组件（包括烤肉的 `CompProperties_TempTransforms`）保持一致。
- 新增配方从 VCE 对应配方复制；原配料、工时、技能要求、研究前置与 `recipeUsers` 不变，只加调味剂并换产物。`fixedIngredientFilter` / `defaultIngredientFilter` 显式覆盖（`Inherit="false"`），在 VCE 原过滤基础上加入 `VCE_Condiments`（并按 VCE 的做法禁用 `VCE_Cheese` 作为正餐原料）。
- 汤的调味剂记在汤料上；电汤锅的 ProcessDef 开启 `transfersIngredientList`，炖好后 10 份汤食都带着调味剂原料记录。

## 调味剂计数：按“件”，不是按“营养”
- `IngredientValueGetter_NutritionWithExtraIngredient`：带 `Condiments` 标签的调味剂每件 = 1 单位。
- 界面上的 `10x 营养 (调料)` 是 `IngredientValueGetter_Nutrition.BillRequirementsDescription()` 的固定文本，VCE 的 Gourmet 也这样显示；功能上按件消耗。
- 单份/批量按上表；汤是 1 锅 10 个。

## 中文描述（DefInjected）
餐食、汤料、汤食的英文原文在 `Defs\Cuisine_VCE_Foods.xml`；中文翻译在 `Languages\ChineseSimplified\DefInjected\ThingDef\Cuisine_VCE_Foods.xml`。
原版料理与中文在 `Defs\Cuisine_Meals.xml`、`Languages\ChineseSimplified\DefInjected\ThingDef\Cuisine_Meals.xml`。
配方中文在 `Languages\ChineseSimplified\DefInjected\RecipeDef\` 下的 `Cuisine_Recipes.xml` 与 `Cuisine_VCE_Recipes.xml`。
需要游戏语言为简体中文才会加载该语言目录。

## 安装 / 更新
把整个 `More Widespread Cuisine for Vanilla Cooking Expanded（料理更广泛的使用）` 文件夹放到 `RimWorld/Mods/` 下，进游戏 Mod 列表勾选。已写 `loadAfter`：VEF、Vanilla Cooking Expanded。更新时覆盖旧文件夹即可；`About\PublishedFileId.txt` 保留。

## 变更
### 1.1.0
- 新增：原版 VCE 的简单/精致/奢侈 面点、烤肉、汤食 的料理版（9 种餐食）。
- 新增：料理烤肉冷冻形态、料理汤料与电汤锅料理加工。
- 移除：包装生存食品（料理）及其两条配方（方便堆叠，也避免给长效生存食品附加调味剂效果）。**注意**：旧存档里如果已经做出了该物品，更新后会变成缺失 def 的未知物品；建议更新前先消耗或丢弃。
- 新增：更完整的中英文说明和 1.1.0 版本号。

### 1.0.0
- 原版 8 种熟食（含包装生存食品）的料理版，16 条配方；已上传 Steam 创意工坊（3858946041）。

## 说明
- 没改原版、VCE 的任何配方或餐食；普通餐食照旧。
- 第一版没有做 VCE 子扩展（Bakery、Fishing、Plants Expanded 等）与其他 mod 的食物，也没有做油炸小吃、奶酪/罐头/面粉等原料。
- 因为餐食 defName 不同，VCE 的升级/统计等以具体 defName 判断的机制不一定会覆盖到料理版（例如厨师随机升级菜品）；这是新餐食 defName 的固有边界。

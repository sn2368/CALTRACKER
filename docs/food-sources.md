# Where the food figures come from

Every entry in `indianFoods.json` (both the Android asset and the web copy) traces to a real source. The 4,525 packaged products carry their Open Food Facts barcode and ODbL attribution in the `source` field. The 363 hand-curated entries - Indian dishes, Indian packaged labels and USDA cuts - are built from the sources documented below, block by block.

## Block 1 - USDA FoodData Central, SR Legacy (44 foods, added 2026-12-31)

- Source: USDA FoodData Central, SR Legacy release, downloaded from
  <https://fdc.nal.usda.gov/fdc-datasets/FoodData_Central_sr_legacy_food_csv_2018-04.zip>
- Licence: public domain. USDA asks for no attribution; the entries still record the source so a
  figure can be traced back.
- Units: the dataset publishes per-100 g values. Each food is stored with the portion it is logged
  in, so a 30 g scoop of whey carries the per-scoop figures and a boiled egg carries one egg.
- Reproduce: `python3 scripts/import-usda-foods.py <path to the unzipped SR Legacy CSVs>`. The script
  holds the curated list of `fdc_id`s and copies the numbers from the dataset.
- Coverage: protein staples (chicken, egg, fish, whey, soy, tofu, tempeh, curd, cottage cheese,
  legumes) and snacks (nuts, seeds, popcorn, chips, nachos, pretzels, chocolate, trail mix, bars).

Each entry's `source` field reads `USDA FoodData Central, SR Legacy (public domain)`.

## Block 2 - McDonald's India, per serve (12 items, added 2026-12-31)

- Source: McDonald's India, "Product Nutritional Information Booklet", downloaded from
  <https://mcdindia.com/wp-content/uploads/2025/12/product-nutritional-information-bookletpdf.pdf>
- Figures are per serve as sold (a McAloo Tikki Burger is one 146 g burger, not 100 g), which is how
  the booklet publishes them and how the app logs a burger.
- Items: McAloo Tikki Burger, McVeggie Burger, Crispy Veggie Burger, McSpicy Paneer Burger,
  McSpicy Paneer Wrap, McChicken Burger, McEgg Burger, Filet-O-Fish Burger, Butter Paneer Grilled
  Burger, Desi Dragon Burger, Veg McMuffin, Pizza Puff.
- Reproduce: `python3 scripts/import-brand-foods.py`. The script holds the transcribed rows and the
  source URL; each entry's `source` field names the booklet.
- Fibre is not printed per item in the booklet, so those entries carry 0 rather than a guess.

## Block 3 - Burger King India, per serve (15 items, added 2026-12-31)

- Source: Burger King India nutritional information chart, downloaded from
  <https://d1rgpf387mknul.cloudfront.net/1708846894pdfnutritionchart25thfebpdf>
- Per serve as published: Crispy Veg, BK Veggie, Crunchy Veg Whopper, Veg Boss Whopper, Veg Masala
  Whopper, Paneer Royale Wrap, Fiery Chicken Wrap, Chicken Whopper, Chicken Boss Whopper, Mutton
  Whopper, Chicken Nuggets 6 pcs, Boneless Chicken Wings 7 pcs, Veg Strips 5 pcs, Chicken Crunchy
  Taco, Cheese Slice.
- Left out on purpose: their fries rows print 273.6 g of carbohydrate in a 72 g serving, which is a
  decimal error in the published chart, and a few items' energy disagrees with their own macros by
  more than 15% (fried wings, choco lava cake). Nothing was repaired by hand.
- Reproduce: `python3 scripts/import-brand-foods.py`.
- Left out on purpose: Desi Dragon Burger. The booklet prints 323.72 kcal beside macros that add up to
  249 kcal, a 30% gap, and the repo's own validator rejects a row that disagrees with itself. Nothing
  was adjusted to make it pass.

## Block 4 - USDA meat and chicken cuts (13 foods, staged 2026-12-31)

- Same dataset and licence as block 1: USDA FoodData Central, SR Legacy, public domain.
- Chicken leg, wing, drumstick, mince and liver; goat, lamb leg, lamb shoulder, lamb mince (keema);
  pork tenderloin and mince; beef top round and brisket. Cooked, per 100 g.
- Indian preps built on these (tandoori, tikka, keema, biryani cuts) are separate dishes and are not
  derived here, so a cut's figure is never presented as a dish's.
- Reproduce: `python3 scripts/import-usda-foods.py <SR Legacy CSVs> --meats`.

## Block 5 - Amul dairy, from Amul's own product pages (6 foods, staged 2026-12-31)

- Source: each product's information page on amul.com, at the serving the page states.
  - Amul High Protein Paneer, per 100 g: 170 kcal, 25 g protein - <http://www.amul.com/products/amul-HP-tin-paneer-info.php>
  - Amul Malai Paneer (tin), per 100 g: 234 kcal, 12 g protein - <https://amul.com/products/amul-tinpaneer-info.php>
  - Amul Fresh Paneer, per 100 g: 296 kcal, 20 g protein - <http://www.amul.com/products/amul-freshpaneer-info.php>
  - Amul Protein Lassi (plain), per 200 ml bottle: 107 kcal, 15 g protein - <http://www.amul.com/products/amul-protein-lassi-plain-info.php>
  - Amul Gold full cream milk, per 100 ml: 87 kcal - <https://amul.com/products/amul-gold-special-info.php>
  - Amul Taaza full cream milk, per 200 ml glass: 130 kcal - <https://www.amul.com/products/amul-taazafullcream-milk-info.php>
- Stored at the serving the page publishes, so no figure is derived by arithmetic.
- Reproduce: `python3 scripts/import-amul-dairy.py`.

## Block 6 - Protein supplements sold in India (4 foods, staged 2026-12-31)

Per scoop, from the brand's own published panel:
- MuscleBlaze Biozyme Performance Whey (Rich Chocolate), 36 g scoop: 140.94 kcal, 25 g protein, 5.58 g carbs, 1.98 g fat - <https://biozyme.muscleblaze.com/labdoor/>
- Nakpro Perform Whey Concentrate, 37 g scoop: unflavoured 146 kcal / 26 g protein / 6.18 g carbs / 1.96 g fat; flavoured 144 kcal / 24 g protein / 7.71 g carbs / 1.92 g fat - <https://nakpro.com/products/nakpro-whey-protein-powder-perform>
- Big Muscles Premium Gold Whey, 37 g scoop: 136.2 kcal, 25 g protein, 5 g carbs, 1.8 g fat - <https://www.bigmusclesnutrition.com/products/premium-gold-whey-protein-1>

Left out, because the brand does not publish a usable panel:
- AS-IT-IS ONE Whey Concentrate: page gives the 35 g scoop size but no macros ("see the pack").
- Optimum Nutrition Gold Standard 100% Whey: page gives 24 g protein per serving but no energy, carbs or fat.
- Avvatar: nutrition is published only as images, no text figures.

## Block 7 - Open Food Facts, Indian packaged products (4,525 foods, staged 2026-12-31)

- Source: Open Food Facts, PackSense India release (25,894 rows), via
  `scripts/import-openfoodfacts.py --all`.
- Licence: Open Food Facts data is offered under the Open Database License (ODbL) v1.0 for the
  database and the Database Contents License (DbCL) v1.0 for the contents. Attribution: "Food data
  from Open Food Facts (openfoodfacts.org), ODbL 1.0". Any redistribution of this data, including in
  this app, must keep that attribution and the ODbL notice.
- It is crowd-sourced, so nothing is imported wholesale. A row is kept only when it has a brand, a
  name of at least two words, energy plus protein, carbohydrate and fat per 100 g or 100 ml, values
  that are physically possible, energy that agrees with its own macros within the repo validator's
  tolerance, energy above zero unless the product is a "zero"/"diet" one, and no more than 2 g of
  carbohydrate on a "zero"/"diet" product. Duplicates by name and by product family (singularised)
  are dropped, and anything already in the list is skipped.
- Counts from this run: kept 4,525; rejected 21,369 - 7,444 incomplete macros, 5,149 rows with no
  brand field, 3,399 no usable name, 2,558 not per 100 g/ml, 1,872 duplicates, 207 energy disagreeing
  with macros, 109 impossible values, 61 already in the list, 52 "zero" products carrying sugar,
  33 junk names, and the single-word names and zero-energy rows dropped by the last two rules.
- Kept by category, largest first: biscuits and cakes 394, cereals 227, sweetened beverages 178,
  milk and yogurt 152, sweets 133, appetisers 130, breakfast cereals 116, bread 108, sauces 88,
  legumes 87, ice cream 80, chocolate 80, potatoes and chips 75, nuts 68, fats 62, artificially
  sweetened drinks 51, dried fruit 47, tea and coffee 47, cheese 36, fruit 35, plus 2,172 the file
  leaves uncategorised.
- Each entry's `source` carries the barcode it came from, so a figure can be checked on Open Food
  Facts directly: `Open Food Facts (ODbL), India pack data, barcode 8901063162914`.
- Accuracy spot check against rows that also exist as brand-label entries: Nutrela Soya Granules
  agreed exactly (345 kcal, 52 vs 53 g protein per 100 g); Amul Protein Blueberry Shake had matching
  macros but an energy figure 18% low, which the import's energy check rejects. Pumpkin seeds across
  four Open Food Facts rows ranged 490-618 kcal, which is why crowd rows are not trusted where a
  brand label exists.
- Cost: the asset goes from 24 KB to 233 KB gzipped, so about 0.2 MB on the APK. Parsing takes 1.8 ms
  and a linear search over the full list 0.38 ms in the web build.

## Block 8 - Indian Nutrient Databank (1 food, added 2027-01-01)

- Source: Indian Nutrient Databank (INDB), "Methi thepla", code OSR104, from
  <https://github.com/lindsayjaacks/Indian-Nutrient-Databank-INDB->. Serving figures shown at
  <https://www.anuvaad.org.in/nutrition-fact/methi-thepla/>.
- Per thepla: 124.6 kcal, 3.2 g protein, 14.9 g carbs, 5.7 g fat, 2.7 g fibre.
- The 36 g weight is derived from INDB's per-serving and per-100 g energy. INDB marks the serving
  unit as guessed.

## Block 9 - Fibre for seven earlier entries (added 2027-01-01)

These entries had no `fiber` field. Values are per stored portion.

| Entry | Fibre | Source |
| --- | ---: | --- |
| Myprotein Impact Whey Concentrate (Mango) | 0 g | The [Indian panel](https://www.myprotein.co.in/p/sports-nutrition/impact-whey-protein/11654605/?variation=15017314) has no fibre line. Ingredients are whey with lecithin, flavouring, colour and sweetener. The [US label](https://us.myprotein.com/p/sports-nutrition/impact-whey-protein/10852500/) for the same range prints 0 g. |
| Myprotein Whey Isolate (Unflavoured) | 0 g | The [Indian panel](https://www.myprotein.co.in/p/sports-nutrition/impact-whey-isolate/11654647/?variation=15083545) has no fibre line. The [US label](https://us.myprotein.com/p/sports-nutrition/impact-whey-isolate/10852482/) prints 0 g. |
| Myprotein Micellar Casein (Unflavoured) | 0 g | The [Indian panel](https://www.myprotein.co.in/p/sports-nutrition/micellar-casein/11654639/) has no fibre line. The [UK panel](https://www.myprotein.com/p/sports-nutrition/impact-casein-powder/10798909/) prints 0.01 g per 100 g, 0 g per 30 g. |
| Amul Processed Cheese Cube | 0 g | [Pack label photo](https://world.openfoodfacts.org/product/8901262020039) on Open Food Facts (ODbL). The panel carries no fibre line, and the product record gives fibre as 0 g per 100 g. |
| Myprotein Mass Gainer (Chocolate Smooth) | 3.8 g | The [Indian panel](https://www.myprotein.co.in/p/sports-nutrition/weight-mass-gainer-blend/11654745/?variation=11654746) has no fibre line, but the mix is 63% ground oats. The [UK panel](https://www.myprotein.com/p/sports-nutrition/impact-weight-gainer/10529988/) for the same recipe prints 3.8 g per 100 g, with the same energy, carbohydrate, sugars and fat. |
| Paneer (IFCT 2017) | 0 g | [IFCT 2017](https://nin.res.in/ebooks/IFCT2017_16122024.pdf), Table 1, L003. The fibre columns are blank, which IFCT defines as below the detectable limit. |
| MuscleBlaze 100% Micellar Casein | 0.35 g | [MuscleBlaze panel](https://www.muscleblaze.com/sv/muscleblaze-100-micellar-casein/SP-38554?navKey=VRNT-72353): 1 g per 100 g, 0.35 g per 35 g scoop. |

## Block 10 - Thekua (1 food, added 2027-01-02)

- Source: Savita Kitchen's own product page, nutrition table,
  <https://savitakitchen.in/product/thekua/>. The page calls the values approximate.
- Per 35 g piece: 160 kcal, 2.3 g protein, 20.3 g carbs, 7.7 g fat, 2.0 g fibre.
- This is a whole wheat and jaggery recipe. Homemade thekua will vary.

## Block 11 - INDB sources for existing dishes (6 entries, updated 2027-01-02)

Indian Nutrient Databank, <https://github.com/lindsayjaacks/Indian-Nutrient-Databank-INDB->. Per-100 g
values scaled to the portion weights already in the app. Values are kcal / protein / carbs / fat / fibre.

| Entry | INDB code | Before | After |
| --- | --- | --- | --- |
| Idli (Steamed) | ASC144 | 78 / 2.4 / 16 / 0.4 / 0.8 | 68.8 / 2.3 / 14.1 / 0.2 / 1.2 |
| Steamed White Rice |	ASC113 |	195 / 4 / 42.5 / 0.5 / 0.6 |	175.8 / 3.9 / 38.6 / 0.3 / 1.9 |
| Peanut Chutney |	ASC385 |	115 / 4.2 / 5.5 / 8.6 / 1.4 |	116.3 / 5.3 / 4.4 / 8.6 / 2.6 |
| Egg Bhurji |	ASC059 |	225 / 13.5 / 5 / 16.8 / 0.8 |	202.8 / 13.4 / 1.8 / 15.9 / 0.3 |
| Home-style Chicken Curry |	ASC240 |	265 / 24 / 7.5 / 15.2 / 1.4 |	232.6 / 21.2 / 6.1 / 13.6 / 2.5 |
| Thepla |	OSR104 |	126 / 3.3 / 15.1 / 5.8 / 2.8 |	124.6 / 3.2 / 14.9 / 5.7 / 2.7 |

## Block 12 - Vada Pav, recipe-based estimate (1 food, added 2027-01-02)

An estimate for one 120 g vada pav, built from USDA FoodData Central, SR Legacy (public domain).
Spices, onion and chutney are not counted.

| Component | FDC ID | Grams | kcal | Protein | Carbs | Fat | Fibre |
| --- | --- | ---: | ---: | ---: | ---: | ---: | ---: |
| Pav (Rolls, hamburger or hotdog, plain) | 172796 | 45 | 125.55 | 4.40 | 22.55 | 1.76 | 0.81 |
| Boiled potato, without skin | 170440 | 50 | 43.00 | 0.86 | 10.00 | 0.05 | 0.90 |
| Gram flour (Chickpea flour, besan) | 174288 | 15 | 58.05 | 3.36 | 8.67 | 1.00 | 1.62 |
| Oil (sunflower, linoleic, less than 60%) | 171017 | 10 | 88.40 | 0.00 | 0.00 | 10.00 | 0.00 |
| Total |  | 120 | 315.00 | 8.62 | 41.22 | 12.81 | 3.33 |
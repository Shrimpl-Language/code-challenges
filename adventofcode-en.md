# Shrimpl Advent of Code 2025

7 days of tiny APIs, data adventures, and Shrimpl puzzles.

This booklet describes the **puzzle side** of Shrimpl Advent of Code 2025. It assumes you are running the official Advent file:

```bash
shrimpl --file app.shr run
# or
shr run
```

Then open the Shrimpl API Studio:

```text
http://localhost:3000/__shrimpl/ui
```

Each day is implemented as one or more HTTP endpoints. You solve the puzzles by:

1. Calling the endpoints from the API Studio.
2. Reading the responses.
3. Modifying the Shrimpl code to add features or compute extra answers.

---

## Day 1 – CSV Detective

**Endpoint**

* `GET /day1/stats`

**Theme**
You are a data detective investigating a mystery CSV with heights and weights.

**What the starter code does**

* Loads a remote CSV with `df_from_csv`.
* Returns the first 10 rows as a dataframe JSON using `df_head`.

**Your tasks**

1. Call `/day1/stats` in the UI and inspect the JSON table.
2. Write down the **exact** column names that appear.
3. Extend the code:

   * Add `/day1/just-hw` that returns only the height and weight columns.
   * Add `/day1/summary` that returns a JSON object with:

     * average height,
     * average weight,
     * number of rows.
4. **Challenge**: Add a query parameter `?min_height=` to `/day1/summary` so that only rows with height ≥ `min_height` are included in the statistics.

---

## Day 2 – Forecasting Shrimp Price (Linear Regression)

**Endpoints**

* `GET /day2/predict/:day`
* `GET /day2/residuals`

**Theme**
A tiny ML model predicts the “price” of shrimp over days 1–5.

**What the starter code does**

* Defines vectors `xs()` (days) and `ys()` (prices).
* Fits a model with `linreg_fit(xs(), ys())`.
* `/day2/predict/:day` returns `linreg_predict(model(), day)`.
* `/day2/residuals` walks over days 1–5 and reports the **largest residual** (biggest absolute error).

**Your tasks**

1. Call `/day2/predict/1` … `/day2/predict/5`. Compare predictions against the true prices:

   * Day 1 → 4
   * Day 2 → 7
   * Day 3 → 9
   * Day 4 → 13
   * Day 5 → 16
2. Verify that `/day2/residuals` matches the largest absolute difference you computed by hand.
3. Extend the code:

   * Add `/day2/predict-range?start=...&end=...` that returns a **JSON** object with predictions for every integer day in `[start, end]`.
4. **Challenge**: Add a second training set (for example a slightly different price curve) and a second model. Expose it as `/day2/predict-alt/:day` and compare which model fits the original 5 points better.

---

## Day 3 – Lost Message (Length & Transformation)

**Endpoint**

* `GET /day3/decode?msg=...`

**Theme**
Messages arrive noisy. You classify and transform them before reading.

**What the starter code does**

* Uses `len(msg)` to classify the message as `"tiny"`, `"short"`, `"medium"`, or `"long"`.
* Returns a string like:

  `"Decoded (short): HELLO SHRIMPL"`

**Your tasks**

1. Try several messages:

   * `/day3/decode?msg=hi`
   * `/day3/decode?msg=He110Shrimpl`
   * `/day3/decode?msg=This+is+a+somewhat+longer+message`
2. Note when each label (tiny / short / medium / long) appears.
3. Change the behaviour:

   * For `tiny` messages, return the text in **lowercase**.
   * For `short` and `medium`, return **uppercase**.
   * For `long`, ignore the input and always return `"TOO LONG"`.
4. **Challenge**: Add a query parameter `mode` with values like `plain`, `shout`, `secret`, and branch on both `mode` and length to decide how to transform the message.

---

## Day 4 – API Treasure Hunt (HTTP + JSON)

**Endpoint**

* `GET /day4/hunt`

**Theme**
You call an external JSON API and treat the JSON body as your treasure map.

**What the starter code does**

* Uses `http_get_json("https://jsonplaceholder.typicode.com/todos/1")`.
* Returns the raw JSON string for that todo.

**Your tasks**

1. Call `/day4/hunt` and inspect the JSON response.
2. From the JSON, write down:

   * the `userId`,
   * the `id`,
   * the `title`,
   * whether the todo is completed.
3. Add a new endpoint `/day4/title` that returns **only** the todo’s title as plain text.
4. **Challenge**: Add `/day4/todo/:id` that calls `https://jsonplaceholder.typicode.com/todos/:id` and returns the JSON body. Use the path parameter to choose which todo to fetch.

---

## Day 5 – Vector Gravity (Dot Product)

**Endpoint**

* `GET /day5/gravity?ax=...&ay=...&bx=...&by=...`

**Theme**
Two vectors in 2D space attract, repel, or are neutral depending on their dot product.

**What the starter code does**

* Builds vectors `A = (ax, ay)` and `B = (bx, by)` with `vec`.
* Computes `tensor_dot(A, B)`.
* Returns:

  * `"Repulsion: <value>"` if dot < 0.
  * `"Neutral"` if dot == 0.
  * `"Attraction: <value>"` if dot > 0.

**Your tasks**

1. Try these calls (predict the outcome before sending):

   * `/day5/gravity?ax=1&ay=0&bx=1&by=0`
   * `/day5/gravity?ax=1&ay=0&bx=-1&by=0`
   * `/day5/gravity?ax=1&ay=1&bx=-1&by=1`
2. Confirm your intuition about angles and the sign of the dot product.
3. Add `/day5/magnitude?ax=...&ay=...` that returns the length of vector A.
4. **Challenge**: Add `/day5/cosine?ax=...&ay=...&bx=...&by=...` that returns the cosine of the angle between A and B using:

   `cos θ = dot(A, B) / (|A| * |B|)`

---

## Day 6 – Shrimpl Sorting Ritual (3-Number Sort)

**Endpoint**

* `GET /day6/ritual?a=...&b=...&c=...`

**Theme**
You must place three runes (numbers) in non-decreasing order using only comparisons and conditionals.

**What the starter code does**

* Converts `a`, `b`, `c` to numbers.
* Uses nested `if` / `elif` logic to build a string like `"Sorted: 1<=2<=5"`.

**Your tasks**

1. Test the endpoint with different permutations:

   * `/day6/ritual?a=3&b=1&c=2`
   * `/day6/ritual?a=5&b=5&c=1`
   * `/day6/ritual?a=-1&b=10&c=0`
2. Check that the order is always non-decreasing.
3. Add `/day6/median?a=...&b=...&c=...` that returns just the **middle** value.
4. **Challenge**: Add `/day6/explain?a=...&b=...&c=...` that returns a short sentence explaining how the three values were ordered (for example, “we swapped a and b because a was larger”).

---

## Day 7 – Tensor Maze (Grid Walk)

**Endpoint**

* `GET /day7/maze`

**Theme**
A shrimp avatar walks four steps on a grid according to a fixed pattern.

**What the starter code does**

* Defines step directions `dx(i)` and `dy(i)` for `i = 0..3`.
* Starts at `(0, 0)` and recursively walks four steps.
* Returns:

  * `"Returned to origin"` if the final position is `(0,0)`,
  * otherwise the coordinate string `"(x,y)"`.

**Your tasks**

1. Call `/day7/maze` and record the final coordinate.
2. By reading `dx(i)` and `dy(i)` in the code, reconstruct the full path (all 5 positions from start to finish).
3. Change the maze so that the shrimp still takes 4 steps but ends somewhere **else** (not at the origin). Update the message accordingly.
4. **Challenge**: Add `/day7/describe` that returns a line of text for each step direction (for example, “Step 1: right”, “Step 2: up”, …). This can be a long concatenated string or a small JSON object.

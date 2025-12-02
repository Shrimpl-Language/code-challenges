Shrimpl Advent of Code 2025

7 天的迷你 API、数据探索和 Shrimpl 解谜。

本手册介绍 Shrimpl Advent of Code 2025 的谜题部分。默认你已在本地运行官方 Advent 文件：

shrimpl --file app.shr run
# 或
shr run

然后在浏览器中打开 Shrimpl API Studio：

http://localhost:3000/__shrimpl/ui

每一天对应一个或多个 HTTP endpoint。解题步骤：
	1.	在 API Studio 中调用这些 endpoints；
	2.	阅读并分析返回结果；
	3.	修改 Shrimpl 源码，添加功能或计算更多答案。

⸻

第 1 天 – CSV 侦探

Endpoint
	•	GET /day1/stats

主题
你是一名数据侦探，要调查一个包含身高和体重的神秘 CSV 文件。

起始代码做了什么？
	•	使用 df_from_csv 加载远程 CSV；
	•	使用 df_head 返回前 10 行 dataframe 的 JSON。

任务
	1.	在 UI 中调用 /day1/stats，仔细观察返回的 JSON 表格。
	2.	把所有列名（字段名）按原样记下来。
	3.	扩展代码：
	•	新增 /day1/just-hw，只返回身高和体重两列；
	•	新增 /day1/summary，返回一个 JSON 对象，包含：
	•	平均身高；
	•	平均体重；
	•	行数（样本数量）。
	4.	挑战：为 /day1/summary 增加查询参数 ?min_height=，只统计身高 ≥ min_height 的行。

⸻

第 2 天 – 虾价预测（线性回归）

Endpoints
	•	GET /day2/predict/:day
	•	GET /day2/residuals

主题
利用一个小小的 ML 模型，用线性回归预测第 1–5 天的“虾价”。

起始代码做了什么？
	•	定义向量 xs()（天数）和 ys()（价格）；
	•	使用 linreg_fit(xs(), ys()) 训练线性回归模型；
	•	/day2/predict/:day 返回 linreg_predict(model(), day)；
	•	/day2/residuals 遍历第 1–5 天，返回最大残差（预测值与真实值的最大绝对差）。

任务
	1.	调用 /day2/predict/1 到 /day2/predict/5，把预测值与真实价格对比：
	•	第 1 天 → 4
	•	第 2 天 → 7
	•	第 3 天 → 9
	•	第 4 天 → 13
	•	第 5 天 → 16
	2.	手动计算每一天的绝对误差，确认 /day2/residuals 是否等于你算出的最大误差。
	3.	扩展代码：
	•	新增 /day2/predict-range?start=...&end=...，返回一个 JSON 对象，包含区间 [start, end] 内每个整数天数的预测价格。
	4.	挑战：定义第二组训练数据和第二个模型，将其暴露为 /day2/predict-alt/:day，比较两个模型在原始 5 个点上的拟合效果。

⸻

第 3 天 – 遗失的信息（长度与变换）

Endpoint
	•	GET /day3/decode?msg=...

主题
信息带着噪声到达，你需要先按长度分类，再做相应变换。

起始代码做了什么？
	•	使用 len(msg) 将消息长度分为 "tiny"、"short"、"medium" 或 "long"；
	•	返回形如 "Decoded (short): HELLO SHRIMPL" 的字符串（消息会转成大写）。

任务
	1.	测试不同消息：
	•	/day3/decode?msg=hi
	•	/day3/decode?msg=He110Shrimpl
	•	/day3/decode?msg=This+is+a+somewhat+longer+message
	2.	观察在什么长度下会得到 tiny / short / medium / long。
	3.	修改行为：
	•	对 tiny 消息，返回小写文本；
	•	对 short 和 medium，返回大写文本；
	•	对 long，不理会原文，一律返回 "TOO LONG"。
	4.	挑战：增加查询参数 mode（例如 plain、shout、secret），根据 mode 与长度共同决定最终的转换方式。

⸻

第 4 天 – API 寻宝（HTTP + JSON）

Endpoint
	•	GET /day4/hunt

主题
调用外部 JSON API，把响应体当成“藏宝图”。

起始代码做了什么？
	•	使用 http_get_json("https://jsonplaceholder.typicode.com/todos/1")；
	•	原样返回该 todo 的 JSON 字符串。

任务
	1.	调用 /day4/hunt，阅读 JSON 内容。
	2.	从 JSON 中记录：
	•	userId；
	•	id；
	•	title；
	•	是否完成（completed）。
	3.	新增 /day4/title endpoint，只返回 todo 的 title 纯文本。
	4.	挑战：新增 /day4/todo/:id，请求 https://jsonplaceholder.typicode.com/todos/:id 并返回其 JSON 内容，使用路径参数 :id 指定 todo 编号。

⸻

第 5 天 – 向量引力（点积）

Endpoint
	•	GET /day5/gravity?ax=...&ay=...&bx=...&by=...

主题
二维空间中的两个向量，根据点积（dot product）的正负决定是吸引、排斥还是中性。

起始代码做了什么？
	•	使用 vec 构造向量 A = (ax, ay) 和 B = (bx, by)；
	•	使用 tensor_dot(A, B) 计算点积；
	•	根据结果返回：
	•	dot < 0 → "Repulsion: <值>"；
	•	dot == 0 → "Neutral"；
	•	dot > 0 → "Attraction: <值>"。

任务
	1.	预测并测试以下调用：
	•	/day5/gravity?ax=1&ay=0&bx=1&by=0
	•	/day5/gravity?ax=1&ay=0&bx=-1&by=0
	•	/day5/gravity?ax=1&ay=1&bx=-1&by=1
	2.	思考角度与点积符号之间的关系（夹角小、接近 90 度、反向等）。
	3.	新增 /day5/magnitude?ax=...&ay=...，返回向量 A 的长度。
	4.	挑战：新增 /day5/cosine?ax=...&ay=...&bx=...&by=...，利用 cos θ = dot(A,B) / (|A| * |B|) 计算两向量夹角的余弦值。

⸻

第 6 天 – Shrimpl 排序仪式（三个数）

Endpoint
	•	GET /day6/ritual?a=...&b=...&c=...

主题
只能使用比较和条件语句，把三个数字排成非递减顺序。

起始代码做了什么？
	•	将 a, b, c 转为数字；
	•	利用一连串 if / elif 组合出类似 "Sorted: 1<=2<=5" 的字符串。

任务
	1.	使用不同输入测试：
	•	/day6/ritual?a=3&b=1&c=2
	•	/day6/ritual?a=5&b=5&c=1
	•	/day6/ritual?a=-1&b=10&c=0
	2.	检查输出是否始终为非递减顺序。
	3.	新增 /day6/median?a=...&b=...&c=...，只返回三个数中的中位数。
	4.	挑战：新增 /day6/explain?a=...&b=...&c=...，返回一小段文字说明排序逻辑（例如“因为 a 比 b 大，所以先交换 a 和 b”）。

⸻

第 7 天 – Tensor 迷宫（网格行走）

Endpoint
	•	GET /day7/maze

主题
小虾在网格世界走 4 步，步伐由 dx(i) 和 dy(i) 控制。

起始代码做了什么？
	•	定义 dx(i) 和 dy(i)（i = 0..3）；
	•	从 (0,0) 出发，递归走 4 步；
	•	结束时：
	•	如果回到 (0,0)，返回 "Returned to origin"；
	•	否则返回坐标字符串 "(x,y)"。

任务
	1.	调用 /day7/maze，记录最终坐标。
	2.	阅读代码中的 dx(i) 和 dy(i)，推导出完整路径（从起点到终点共 5 个坐标）。
	3.	修改迷宫：仍然走 4 步，但让终点变成不同位置。如果不再回到原点，也要调整返回信息。
	4.	挑战：新增 /day7/describe，为每一步生成一行文字说明（例如“第 1 步：向右”，“第 2 步：向上”等），可以是长字符串，也可以是一个简单的 JSON 对象。
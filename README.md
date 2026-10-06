# 悉尼幸福指数分析 / Sydney Happiness Index Analysis

[中文](#chinese) · [English](#english)

<a id="chinese"></a>

## 中文

使用 **Python 与 PostgreSQL/PostGIS** 整合人口和地理数据，比较悉尼不同地区的资源可用性，并分析其与收入的关系。

项目覆盖 Parramatta、Inner South West 和 South West 的 **109 个 SA2 地区**，结合艺术与休闲企业、交通站点、学校学区及带有酒店标签的兴趣点构建**资源可用性指数**。该指数反映所选资源指标，不直接衡量居民的主观幸福感。

**快速查看：**[分析 Notebook](sydney_analysis/Code/code.ipynb) · [原始报告与数据库关系图](sydney_analysis/Group_report.docx)

### 关键结果

| 分析问题 | 已保存输出中的证据 | 结果含义 |
| --- | --- | --- |
| Parramatta 内部的得分差异有多大？ | Ermington–Rydalmere：**0.9519**；North Parramatta：**0.9486**；Parramatta–South：**0.0200**；Yennora Industrial：**0.0194**。 | 同一区域内部差异明显，单看区域均值会掩盖这些差异。 |
| 资源得分是否与收入相关？ | PostgreSQL `CORR` 得到 **Parramatta** 得分与收入中位数的相关系数 **r = 0.206184**。 | 存在弱正相关，不能据此推断因果关系。 |
| 三个区域的平均得分有何差异？ | Parramatta：**0.53**；Inner South West：**0.47**；South West：**0.47**，与图表中的四舍五入结果一致。 | 仅作描述性比较：各区域独立标准化，不能据此判断跨区域的绝对资源水平。 |

![Parramatta 的 34 个 SA2 地区资源得分](assets/parramatta-sa2-scores.png)

*数据来源为 Notebook 保存的 SQL 输出、图表和地图提示信息。图中得分保留两位小数；项目没有检验区域差异的统计显著性。*

### 数据与分析范围

Notebook 选择大悉尼地区中 SA2 数量最多的三个 SA4 区域：**Inner South West（41 个）、Parramatta（34 个）和 South West（34 个）**。SA2 是本项目的基本分析单位，SA4 是包含多个 SA2 的更大区域。

| 数据 | 分析用途 | 仓库收录情况 |
| --- | --- | --- |
| [Businesses.csv](database/Businesses.csv) | 企业行业及营业收入分组；筛选艺术与休闲服务业。 | 已收录：**12,217 行**。 |
| [Population.csv](database/Population.csv) | 按年龄组计算总人口和 0–19 岁人口，作为指标分母。 | 已收录：**373 行**。 |
| [Income.csv](database/Income.csv) | 按 SA2 编码将收入中位数与资源得分关联。 | 已收录：**642 行**。 |
| [Catchments.zip](database/Catchments.zip) | 小学、中学及未来学校的学区多边形。 | 已收录；Notebook 显示合并后有 **2,128 条记录**。 |
| `stops.txt` | 交通站点坐标。 | 未收录；已保存输出显示 **114,718 条记录**。 |
| `SA2_2021_AUST_GDA2020.shp` 及配套文件 | 地区边界、名称及 SA2 与 SA4 的对应关系。 | 未收录。 |
| NSW Spatial Services POI API | 使用 SA2 外接矩形及 `text="hotel"` 获取计数。 | 仅有采集代码和已保存计数，无独立 API 数据快照。 |

上述规模指输入数据集。报告说明文件通过 Canvas 提供，但未记录原始下载链接和日期。

### 分析流程与关键判断

**Python 读取与清洗 → PostgreSQL/PostGIS 入库 → 关系与空间查询 → 四项资源指标 → 区域内 z-score 标准化 → 综合得分 → 可视化与收入相关分析**

**Python** 负责输入处理、API 采集、数据入库和可视化；**SQL** 负责关联、空间匹配、聚合和评分。项目由小组完成，报告明确 **Yuhao Chai 负责 Parramatta 区域**。

1. **先核对企业总数。** 将六个营业收入分组相加：Braidwood 的第一条记录由 **296 修正为 295**，使总数与原始分组一致。
2. **为指标选择合适的分母。** 计算每 **1,000 名居民**的艺术企业数量，以及每 **1,000 名 0–19 岁人口**的学区面积指标。交通站点和兴趣点保留原始计数。
3. **将空间位置与人口数据连接。** 用 `ST_Within` 将站点归入 SA2，用 `ST_Intersects` 关联学区，再通过 SA2 编码连接人口和收入。
4. **统一不同量纲。** SQL 计算 `(指标值 − 区域均值) / 区域标准差`，对四项 z-score 等权求和，再应用 sigmoid：

   ```text
   total_z = z_art_per1000 + z_stop_count + z_school_peryoung + z_poi_hotel_count
   s_score = 1 / (1 + exp(-total_z))
   ```

   sigmoid 在四舍五入前保留排序。Parramatta 的 `CORR(s_score, total_z)` 为 **0.984465**，反映的是得分变换关系，并非对幸福感的有效性验证。
5. **与收入进行比较。** 将收入中位数与最终得分关联。Parramatta 的弱相关结果限制了对经济差异的进一步解释。

### SQL 分析

数据库结构定义和查询均嵌入 Notebook，仓库没有独立的 `.sql` 文件。

| 分析任务 | 实际使用的 SQL 技术 | 已保存结果示例 |
| --- | --- | --- |
| 每千人艺术企业数量 | CTE、`JOIN`、`SUM`、`GROUP BY`、`COALESCE` 和数值舍入。 | Auburn–Central：**7 家企业**，每千人 **0.355999 家**。 |
| 地区内交通站点数量 | 空间 `LEFT JOIN`、`ST_Within`、`COUNT`、`GROUP BY`；保留无匹配站点的地区。 | Auburn–Central：**141 个站点**。 |
| 学区面积指标 | CTE、`ST_Intersects`、面积聚合、年龄组求和及用于处理零分母的 `NULLIF`。 | Auburn–Central：每千名年轻人口 **34.054454 km²**，采用下文说明的聚合规则。 |
| 标准化及收入比较 | 视图、标量子查询、`AVG`、`STDDEV`、`EXP`、类型转换和 `CORR`。 | Parramatta 得分与收入的相关系数：**0.206184**。 |

Notebook 为 SA2 编码、SA4 名称建立索引，并为 SA2 几何字段建立 **GiST 空间索引**，对应后续关联和空间查询；没有提供性能基准测试。

### Python 分析与可视化

- **pandas：**CSV 清洗、总数核对、年龄分组、标识符类型处理、数据合并和指标相关分析。
- **GeoPandas、Shapely、GeoAlchemy2：**读取 Shapefile、构建站点几何、获取外接矩形和准备 WKT 几何数据。
- **requests：**从 NSW ArcGIS 获取兴趣点计数，每次请求间隔一秒。
- **Matplotlib、NumPy：**得分分布、排序、收入散点图及探索性的 `polyfit` 趋势线。
- **Folium、branca：**利用 PostGIS 返回的 GeoJSON 绘制交互式多边形、得分配色和提示信息。

![三个区域的收入中位数与资源得分](assets/income-vs-resource-score.png)

*图中包含三个区域；r = 0.206184 仅适用于 Parramatta。直线为探索性拟合。*

[指标相关性图](assets/component-correlations.png) · [包含箱线图、区域均值和交互地图的 Notebook](sydney_analysis/Code/code.ipynb)

指标相关性图中的 `area` 指**每千名年轻人口的学区面积**。综合得分与自身组成指标的相关性，不能解释为因果效应或预测模型的特征重要性。

### 影响结果解释的限制

- **相对指数：**各 SA4 独立标准化，四项资源指标采用等权，没有主观幸福感数据用于验证。
- **空间聚合：**兴趣点查询的外接矩形可能包含 SA2 边界外的位置。学区查询累加所有相交学区的**完整面积**，包括小学、中学及未来学区，没有裁剪或去除重叠，不能代表唯一覆盖面积或学校容量。
- **异常值：**Rookwood Cemetery 仅有 **5 名居民及 1 名 0–19 岁人口**，其学区指标为 **136,461.794390**。极小分母可能主导区域标准化；部分缺失或未定义的数值被替换为零。
- **探索性证据：**分析为单次数据快照，未进行因果分析或假设检验。报告中的统计显著性结论没有对应的已实现检验。

### 工具与仓库导航

Notebook 记录的环境为 **Python 3.12.4**。除上述 Python 库外，数据库集成使用 **SQLAlchemy、psycopg2 与 PostgreSQL/PostGIS**。

| 文件或目录 | 值得查看的内容 |
| --- | --- |
| [sydney_analysis/Code/code.ipynb](sydney_analysis/Code/code.ipynb) | `TASK1`：清洗与数据库结构；`Task 2`：兴趣点采集；`Task3` **3.2–3.7**：SQL 指标与评分；`Visualization` 和 `Correlation analysis`：结果。 |
| [sydney_analysis/Group_report.docx](sydney_analysis/Group_report.docx) | 原始讨论、图表和数据库关系图。 |
| [database/](database/) | 三个输入 CSV 和学区 Shapefile 压缩包。 |
| [assets/](assets/) | 从 Notebook 已保存输出原样提取的 README 图表。 |

### 查看结果与运行项目

**查看结果：**已保存的表格和图表无需数据库。Folium 地图需要将 Notebook 标记为可信，并访问外部地图资源。

**完整重跑尚未验证：**仓库缺少 `stops.txt`、SA2 边界、`Credentials.json`、数据库备份和依赖版本锁定文件。

1. 准备与已记录内核兼容的 Python 环境并安装依赖：

   ```bash
   python -m pip install jupyter pandas numpy matplotlib geopandas shapely requests \
     sqlalchemy psycopg2-binary geoalchemy2 folium branca seaborn plotly
   ```

   Notebook 还导入了 Seaborn 和 Plotly。依赖没有锁定版本。
2. 使用启用 **PostGIS 的独立 PostgreSQL 数据库**：导入单元会执行 `DROP TABLE ... CASCADE`。
3. 补齐缺失数据，解压 `database/Catchments.zip` 并调整文件路径，包括 Windows 专用的 Shapefile 路径。核对坐标系：Notebook 将 GDA2020 命名文件中的 SA2 坐标直接赋予 SRID **4283**，没有明确重投影。
4. 在 Notebook 工作目录添加本地 `Credentials.json`，包含 `host`、`user`、`password` 和 `port`。连接函数也将 `user` 用作数据库名称。不要将凭据纳入版本控制。
5. 处理两处新数据库预览查询问题：人口导入单元在 `income` 创建前查询该表；Parramatta 兴趣点导入单元查询的是 `public.parramatta`，而非 `public.parramatta_hotel`。
6. 按顺序执行：**连接 → 清洗与建表 → 兴趣点采集 → 指标 → 评分 → 可视化与相关分析**。SQL 通过 Notebook 执行；实时 API 计数可能与已保存结果不同。

### 项目体现的能力

项目展示了**数据清洗、数据库设计、空间 SQL、基于人口的指标构建、统计变换和可视化表达**。所选资源指标在 Parramatta 内部差异明显，与收入中位数仅弱相关；指数本身的假设限制了更广泛的结论。

---

<a id="english"></a>

## English

Using **Python and PostgreSQL/PostGIS** to combine demographic and geographic data, compare local resource availability, and examine its relationship with income.

The project builds a **resource availability index** across **109 SA2 areas** in Parramatta, Inner South West and South West. It combines arts and recreation businesses, transport stops, school catchments and hotel-labelled points of interest. The index measures selected resource proxies, rather than residents' reported happiness.

**Start here:** [Analysis notebook](sydney_analysis/Code/code.ipynb) · [Original report and database diagram](sydney_analysis/Group_report.docx)

### Key Results

| Question | Evidence from saved outputs | Interpretation |
| --- | --- | --- |
| How much do scores vary within Parramatta? | Ermington–Rydalmere: **0.9519**; North Parramatta: **0.9486**; Parramatta–South: **0.0200**; Yennora Industrial: **0.0194**. | Substantial variation within one region, concealed by a regional average. |
| Is the score associated with income? | PostgreSQL `CORR`: **r = 0.206184** with median income in **Parramatta**. | A weak positive association, with no causal conclusion. |
| How do regional means differ? | Parramatta: **0.53**; Inner South West: **0.47**; South West: **0.47**, rounded as in the chart. | Descriptive only: separate regional standardisation prevents an absolute resource ranking across regions. |

![Resource scores across the 34 Parramatta SA2 areas](assets/parramatta-sa2-scores.png)

*Source: saved notebook SQL outputs, charts and map tooltips. Chart labels round scores to two decimals; regional differences have not been tested for statistical significance.*

### Data and Scope

The notebook selects the three Greater Sydney SA4 regions with the most SA2 areas: **Inner South West (41), Parramatta (34) and South West (34)**. SA2 is the local analysis unit; SA4 groups these areas.

| Input | Role | Repository availability |
| --- | --- | --- |
| [Businesses.csv](database/Businesses.csv) | Industry counts and revenue bands; select Arts and Recreation Services. | Included: **12,217 rows**. |
| [Population.csv](database/Population.csv) | Age bands for total and ages 0–19 denominators. | Included: **373 rows**. |
| [Income.csv](database/Income.csv) | Join median income to resource scores by SA2 code. | Included: **642 rows**. |
| [Catchments.zip](database/Catchments.zip) | Primary, secondary and future school catchment polygons. | Included; notebook reports **2,128 combined records**. |
| `stops.txt` | Transport-stop coordinates. | Not included; saved output reports **114,718 records**. |
| `SA2_2021_AUST_GDA2020.shp` and companion files | Area boundaries, names and SA2–SA4 relationships. | Not included. |
| NSW Spatial Services POI API | Counts using SA2 bounding boxes and `text="hotel"`. | Code and saved counts only; no separate API snapshot. |

Sizes refer to input datasets. The report describes the files as supplied through Canvas; original download links and dates are undocumented.

### Analysis Approach

**Python ingestion and cleaning → PostgreSQL/PostGIS loading → relational and spatial queries → four resource indicators → regional z-scores → composite score → visualisation and income correlation**

**Python** prepares inputs and API responses, loads tables and visualises results. **SQL** performs joins, spatial matching, aggregation and scoring. This is a group project; the report attributes the **Parramatta region to Yuhao Chai**.

#### Key Analysis and Reasoning

1. **Reconcile business totals.** Sum six revenue bands before analysis: Braidwood's first record changes from **296 to 295**, aligning its total with the supplied components.
2. **Match denominators to demand.** Calculate arts businesses per **1,000 residents** and the school measure per **1,000 people aged 0–19**. Stops and POI results remain raw counts.
3. **Connect locations to demographic data.** `ST_Within` assigns stops to SA2 polygons; `ST_Intersects` associates catchments. SA2 identifiers then connect these results to population and income.
4. **Combine different units.** SQL calculates `(value − regional mean) / regional standard deviation`, gives the four z-scores equal weight and applies a sigmoid:

   ```text
   total_z = z_art_per1000 + z_stop_count + z_school_peryoung + z_poi_hotel_count
   s_score = 1 / (1 + exp(-total_z))
   ```

   The sigmoid preserves ordering before rounding. Parramatta's `CORR(s_score, total_z)` is **0.984465**, describing the transformation rather than validating happiness.
5. **Compare with income.** Join median income to final scores. The weak Parramatta correlation limits conclusions about economic differences.

### SQL Analysis

All schema definitions and queries are embedded in the notebook; there are no standalone `.sql` files.

| Analysis task | SQL techniques used | Example saved result |
| --- | --- | --- |
| Arts businesses per 1,000 residents | CTEs, `JOIN`, `SUM`, `GROUP BY`, `COALESCE` and rounding. | Auburn–Central: **7 businesses**, **0.355999 per 1,000 residents**. |
| Transport stops within an area | Spatial `LEFT JOIN`, `ST_Within`, `COUNT`, `GROUP BY`; retain zero-match areas. | Auburn–Central: **141 stops**. |
| School catchment measure | CTEs, `ST_Intersects`, area aggregation, age-band totals and `NULLIF` for zero denominators. | Auburn–Central: **34.054454 km² per 1,000 young people**, using the aggregation rule below. |
| Standardisation and income comparison | Views, scalar subqueries, `AVG`, `STDDEV`, `EXP`, numeric casts and `CORR`. | Parramatta score–income correlation: **0.206184**. |

Indexes on SA2 code and SA4 name, plus a **GiST index** on SA2 geometry, target later joins and spatial queries. No performance benchmark is included.

### Python Analysis and Visualisations

- **pandas:** CSV cleaning, totals, age groups, identifier types, concatenation and component correlations.
- **GeoPandas, Shapely, GeoAlchemy2:** shapefiles, stop points, bounding boxes and WKT geometries.
- **requests:** POI counts from NSW ArcGIS, pausing one second between requests.
- **Matplotlib, NumPy:** distributions, rankings, income scatter plots and exploratory `polyfit` trend lines.
- **Folium, branca:** interactive polygons, score colours and tooltips from PostGIS GeoJSON.

![Median income versus resource score across the three regions](assets/income-vs-resource-score.png)

*The plot covers three regions; r = 0.206184 applies only to Parramatta. Lines are exploratory fits.*

[Component correlation chart](assets/component-correlations.png) · [Notebook with boxplots, regional means and the saved interactive map](sydney_analysis/Code/code.ipynb)

The component chart's `area` means **school catchment area per 1,000 young people**. Correlations with the score's own components are not causal effects or predictive feature importance.

### Limitations That Affect Interpretation

- **Relative index:** separate SA4 standardisation, equal weights and four resource proxies; no subjective wellbeing validation.
- **Spatial aggregation:** POI bounding rectangles can include locations outside an SA2. School queries sum the **entire area of intersecting catchments**, including primary, secondary and future polygons, without clipping or deduplicating coverage. This does not measure unique coverage or capacity.
- **Outliers:** Rookwood Cemetery has **5 residents and 1 person aged 0–19**; its saved school metric is **136,461.794390**. Small denominators can dominate regional standardisation. Some missing or undefined values are replaced with zero.
- **Exploratory evidence:** a snapshot without causal analysis or hypothesis testing. The report's statistical-significance claims lack implemented tests.

### Tools and Repository Guide

The notebook records **Python 3.12.4**. Database integration uses **SQLAlchemy and psycopg2** with **PostgreSQL/PostGIS**, alongside the Python libraries above.

| Location | What to inspect |
| --- | --- |
| [sydney_analysis/Code/code.ipynb](sydney_analysis/Code/code.ipynb) | `TASK1`: cleaning/schema; `Task 2`: POI collection; `Task3` **3.2–3.7**: SQL indicators/scoring; `Visualization` and `Correlation analysis`: results. |
| [sydney_analysis/Group_report.docx](sydney_analysis/Group_report.docx) | Original discussion, figures and database diagram. |
| [database/](database/) | Three input CSVs and the catchment shapefile archive. |
| [assets/](assets/) | README figures extracted unchanged from saved notebook outputs. |

### Reviewing and Running the Project

**Review:** saved tables and charts need no database. The Folium map needs a trusted notebook and external map assets.

**Full rerun is not verified:** `stops.txt`, SA2 boundaries, `Credentials.json`, a database dump and a dependency lockfile are absent.

1. Prepare a Python environment compatible with the recorded kernel and install dependencies:

   ```bash
   python -m pip install jupyter pandas numpy matplotlib geopandas shapely requests \
     sqlalchemy psycopg2-binary geoalchemy2 folium branca seaborn plotly
   ```

   Seaborn and Plotly are also imported. Versions are unpinned.
2. Use a **dedicated PostgreSQL database with PostGIS**: import cells execute `DROP TABLE ... CASCADE`.
3. Supply missing data, unpack `database/Catchments.zip` and adjust file paths, including Windows-specific shapefile paths. Check coordinate systems: the notebook assigns SRID **4283** to SA2 coordinates from a GDA2020-named file without an explicit reprojection.
4. Add local `Credentials.json` with `host`, `user`, `password` and `port` in the notebook's working directory. The helper uses `user` as the database name too. Keep credentials untracked.
5. Address two fresh-database preview issues: the population-load cell queries `income` before creation; the Parramatta POI-load cell queries `public.parramatta` instead of `public.parramatta_hotel`.
6. Execute in order: **connection → cleaning/schema → POI collection → indicators → scoring → visualisation/correlation**. SQL runs through the notebook. Live API counts may differ from saved results.

### Skills Demonstrated

The project demonstrates **data cleaning, database design, spatial SQL, population-based indicators, statistical transformation and visual communication**. The selected resources vary substantially within Parramatta and correlate weakly with median income; the index's assumptions limit broader conclusions.

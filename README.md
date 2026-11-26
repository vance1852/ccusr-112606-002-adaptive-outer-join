# 抽检关系对照的受限外连接与执行换挡

合成清册列出启动前的关系及设备事实。两份事件使用同一清册，分别从头开始。出现于记录中的请求不保证已经受理，结果记录可能比申请更晚到达。

## 资料约定

`examples/inventory.json` 是清册。事件文件每行一个 JSON 对象，`at` 为到达记录端的演练时钟，同一时刻按文件顺序。业务发生顺序另由实际的事务位置、版本或设备观察给出。字段解释如下。

left/right 的 id 都是独立源行身份。源事务位置从 4 起递增。in_dates 约束 ON 中两行 day 差绝对值。left_region 是执行连接前只对左源应用的过滤。memory/temp 是按送往执行器的 UTF-8 JSON 单行实际编码长度计算的受限空间，输出一条已交付行可离开该预算。stats 的键规模只是预估。inner/left/full 是已登记三种连接形态。

examples/shift.jsonl 是值班记录，examples/comparison.jsonl 是独立对照。

## 本地运行

在项目根目录使用 Python 3.11 和标准库中的 SQLite。

```sh
python3 sources.py examples
python3 -m unittest discover -s tests -v
```

浏览程序将原样资料导入内存库，显示各来源记录数和 SQLite 完整性结果。使用 `--database` 可选定一个新文件持有同样的原始资料。

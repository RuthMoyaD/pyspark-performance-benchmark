# PySpark Performance Benchmark

This project is a local benchmark built with PySpark to compare the performance of RDDs against DataFrames, as well as the storage footprint and read latency of CSV versus Parquet. Everything was executed locally on a single machine using `local[*]` to avoid cloud costs while still working with a moderately large dataset of 3,533,286 rows (`2019-Dec.csv`, around 405 MB).

## Environment

The benchmark was originally tested on Windows, but large RDD actions repeatedly stalled during execution. Moving the workflow to WSL2 with Ubuntu solved the issue completely. The final setup runs on Python 3.12.16 inside a virtual environment (`venv_wsl`), OpenJDK 17, and PySpark 3.5.3, executed through Jupyter Notebooks in VS Code.

![Spark Setup](/pyspark-performance-benchmark/docs/01_spark_setup.jpg)

## Repository Structure

The notebook containing all the benchmark code and outputs is located at `notebooks/pyspark_benchmark.ipynb`. Local datasets (`data/raw/` and `data/output/`) and the virtual environment (`venv_wsl/`) are excluded from version control through `.gitignore`. Benchmark screenshots are stored in `docs/screenshots/`.

## RDD vs DataFrame Benchmark

To compare both APIs, the same three operations were timed with `time.perf_counter()`: a full row count, a numeric filter (`price > 20`), and a sum aggregation grouped by `category_id`.

| Query | Description | RDD Time (s) | DataFrame Time (s) |
| :--- | :--- | :---: | :---: |
| Query 1 | Total row count (3,533,286 rows) | 4.5363 | 2.0141 |
| Query 2 | Filter `price > 20` (265,754 rows) | 3.9657 | 2.1091 |
| Query 3 | Sum of `price` by `category_id` | 4.0845 | 2.6420 |

DataFrames were consistently faster than RDDs across all three queries. With RDDs, every line is parsed and processed in Python workers after being serialized from the JVM, while DataFrames delegate execution directly to Spark's JVM engine over typed columns.

![RDD vs DataFrame Times](/pyspark-performance-benchmark/docs/02_rdd_vs_dataframe_times.jpg)

## CSV vs Parquet Benchmark

After loading the dataset into a DataFrame, it was written back to disk in both CSV (with header) and Parquet formats under `data/output/`. Then the total folder size in MB and the time required to read each dataset back and execute `.count()` were measured.

| Format | Disk Size (MB) | Read Time (s) |
| :--- | :---: | :---: |
| CSV | 419.22 | 6.6645 |
| Parquet | 84.48 | 0.5365 |

Parquet reduced disk usage by roughly 5x compared to CSV and was over 12x faster to read back. In a real data pipeline, storing intermediate or analytical tables in Parquet directly lowers storage costs and speeds up downstream queries.

![Disk Size Comparison](/pyspark-performance-benchmark/docs/03_disk_size_comparison.jpg)

![Read Performance CSV vs Parquet](/pyspark-performance-benchmark/docs/04_read_performance_csv_vs_parquet.jpg)

## How to Run

To reproduce the benchmark locally, create a Python virtual environment, install the dependencies listed in `requirements.txt`, and make sure Java 17 is installed on the system. Place the `2019-Dec.csv` dataset inside `data/raw/`, open `notebooks/pyspark_benchmark.ipynb` in VS Code or Jupyter using that virtual environment as the kernel, and run the cells in order.

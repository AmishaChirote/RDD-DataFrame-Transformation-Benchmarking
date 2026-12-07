# RDD/DataFrame Transformation Benchmarking

Data Processing with Spark

Amisha Chirote 

## About

In this activity I did the same transformations on a Spark RDD and a Spark DataFrame and compared their results and speed. I also tested caching, partitions and the Spark UI.

## Files

- `CO3_Activity2.ipynb` : full notebook (code and outputs)
- `RDD_vs_DataFrame_Report_Amisha_Chirote.docx` : comparison report with screenshots
- `screenshots/` : Spark UI and notebook screenshots

## Dataset

NYC Yellow Taxi trip data, January 2024 (Parquet, 48 MB, 2,964,624 rows).
It is not included here. The notebook downloads it with `wget`.

Download link: https://d37ci6vzurychx.cloudfront.net/trip-data/yellow_tripdata_2024-01.parquet

I used 6 columns: passenger_count, trip_distance, payment_type, fare_amount, tip_amount and total_amount.

## What I did

1. Loaded the data into a DataFrame and made an RDD from it.
2. Did the same steps on both: filter, map, group by, average, a multi-step job and a join.
3. Tested caching, persistence (MEMORY_AND_DISK), repartition and shuffle partitions.
4. Checked the Spark UI (jobs, stages, executors, storage and SQL).

## Results

Both APIs gave the same answers: 228,254 trips longer than 10 miles and an average fare of 18.175.

| Test | DataFrame | RDD |
|---|---|---|
| Group by payment type, no cache | 0.642 s | 19.240 s |
| Group by payment type, with cache | 1.444 s | 13.160 s |

- DataFrame was much faster than RDD (0.64 s against 19.24 s).
- Cache helped the RDD (about 32% faster) but not the DataFrame. The data is small, so the DataFrame difference is mostly noise.
- Repartition from 2 to 16 partitions made the job slower (5.369 s against 0.462 s) because of the full shuffle.
- Shuffle partitions 200 to 8 made it faster (0.365 s against 0.661 s).

## Spark UI notes

- 55 jobs completed. 61 stages completed and 20 skipped.
- The slowest stage was the RDD reduceByKey (21 s). The same DataFrame stages took 0.2 to 0.4 s.
- Executors: 2 cores, 115 tasks, no failed tasks, GC only 7 s.
- Storage: RDD cache 60.5 MiB, DataFrame cache 96.6 MiB.

## How to run

1. Open `CO3_Activity2.ipynb` in Google Colab.
2. Use Runtime > Run all. The notebook downloads the dataset by itself.
3. The ngrok cell asks for a token and is only needed to open the Spark UI. You can skip it if you do not need the Spark UI.

## Notes

- Most timings are single runs, so small differences can be noise.
- Spark ran in local mode with 2 cores.

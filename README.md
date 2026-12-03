# gcp-bigquery-sql-utils

Reference SQL snippets for analyzing data in Google BigQuery: date arithmetic, string concatenation, and a small log-generation example.

## How to run

1. Open the [BigQuery console](https://console.cloud.google.com/bigquery) in a GCP project you can query.
2. Paste one of the scripts below into the query editor.
3. Adjust project, dataset, and table names if they differ from the sample.

The date-functions script queries `studies-377005.raw.spotify` and is written against the public [Spotify Charts](https://www.kaggle.com/datasets/dhruvildave/spotify-charts) dataset shape. If you do not have that table in your project, change the `FROM` clause to a table of your own that has a date column, or load the Kaggle dataset first.

## Repository layout

| Path | What it shows |
| --- | --- |
| `date_functions/date_add_sub_diff.sql` | `DATE_ADD`, `DATE_SUB`, and `DATE_DIFF` over a song-date column, limited to 1,000 distinct rows. |
| `string_functions/concat_vs_operator.sql` | Side-by-side comparison of `CONCAT(first_name, ', ', age)` and the `||` operator on a small `Employees` CTE. |
| `generate_log_example.sql` | Example query for generating a simple log-style result set. |

## Requirements

- A Google Cloud project with the BigQuery API enabled
- Permission to run queries in that project (`bigquery.jobs.create` and read access to the referenced tables)

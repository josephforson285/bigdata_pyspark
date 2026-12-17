# Big data analytics with PySpark

Coursework in **big data processing and machine learning** with PySpark, the Python interface to Apache Spark. It covers cleaning and joining tables, analysing a census of 25.7 million people, and classifying songs by genre.

| Notebook | What it covers |
|---|---|
| [1. PySpark DataFrames](notebooks/01_pyspark_dataframes.ipynb) | Reading and writing CSV and Parquet, schemas, text cleaning, dates, arrays, joins and fuzzy matching |
| [2. Census analysis and music genres](notebooks/02_census_and_music_genres.ipynb) | Large-scale aggregation of census data, then a 23-class music genre classifier |

## Census analysis

The data has 25,674,196 people in 6,079,876 households. Main results:

- **Languages:** 37% of households have at least one member who speaks two or more languages.
- **Literacy:** 63.3% of people can read and write the local language, 27.7% French and 9.6% English. Missing answers are counted as "no", so the true rates may be higher.
- **Data quality:** about 8% of language and education answers are blank, and over half of the occupation codes.

<img src="figures/missing_values.png" alt="Share of missing values in each census column" width="560">

### About this data

The assignment described it as Rwandan household data, but its totals match the **2018 census of Madagascar**: the same national population, and the same counts for its two largest regions ([population figures](https://www.citypopulation.de/en/madagascar/admin)). The place names in the notebook are therefore wrong, so this README does not report results by province or district.

Individual records and download links were removed from the notebook to protect the people in the census. Only summary results remain.

## Music genre classification

The [Beats dataset](https://www.kaggle.com/caparrini/beatsdataset) has 2,300 electronic songs, 100 from each of 23 genres, described by 71 audio features such as tempo, energy and tone. Accuracy on 403 test songs:

| Model | Features | Accuracy |
|---|---:|---:|
| **Random forest (tuned)** | 71 | **48.4%** |
| Logistic regression | 71 | 44.2% |
| Neural network (multilayer perceptron) | 30 | 42.4% |
| Logistic regression (tuned) | 30 | 40.2% |

Guessing at random would score about 4%, so the models learned real patterns, though many similar genres are still confused. Using all 71 features worked better for logistic regression than the 30 selected ones.

![Average tempo by genre](figures/bpm_by_genre.png)

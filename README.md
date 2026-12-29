<!-- flight-log-visuals:start -->
<p align="center"><img src="docs/flight-log/flight-log-motion.gif" width="720" alt="Movie Recommendation Notebook — Flight-Log project identity" /></p>
<p align="center"><img src="docs/flight-log/flight-log-workflow.gif" width="720" alt="Documented workflow: Load movie data → Compare content → Recommend films" /></p>
<!-- flight-log-visuals:end -->

# Movie Recommendation System

A Python notebook that recommends related movies using their content. It works with the TMDB movie and credits datasets.

## How it works

- Load the two CSV datasets and prepare movie metadata for analysis.
- Convert movie descriptions into numerical text features using TF-IDF.
- Compare movies with a sigmoid similarity kernel to return related titles.
- Inspect the results in the Jupyter notebook.

## Files

| File | Purpose |
| --- | --- |
| [recommender.ipynb](recommender.ipynb) | Data preparation and recommendation experiment |
| [tmdb_5000_movies.csv](tmdb_5000_movies.csv) | Movie metadata |
| [tmdb_5000_credits.csv](tmdb_5000_credits.csv) | Movie credits |

![Project overview](image.jpg)

## Run locally

```bash
git clone https://github.com/abhays02/Movie-Recommendation-System.git
cd Movie-Recommendation-System
python -m pip install jupyter numpy pandas scikit-learn matplotlib seaborn
jupyter notebook recommender.ipynb
```

Run the notebook cells in order. This repository is a recommendation experiment rather than a deployed service. The source data and code are available for review.

## Contributing

Open an issue or submit a pull request. The previous README listed the MIT license; the current repository root does not contain a standalone license file.

GitHub: [abhays02](https://github.com/abhays02)

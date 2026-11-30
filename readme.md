# ChessViz — how much does the opening decide a chess game?

**Live demo: [maxime-antoine-dev.github.io/chess-viz](https://maxime-antoine-dev.github.io/chess-viz/)**

![Chess opening visualization](thumbnail.png)

Linked, interactive D3.js visualizations of chess openings, built from the
[Lichess open database](https://database.lichess.org/). They answer three questions:

- **Which openings are played most, and what results do they give** — by Elo range?
- **How accurately do players play the opening?**
- **After losing the advantage in the opening, can you come back?**

It is aimed at players building an opening repertoire who want to see the global trends
behind it. Every view shares the same filters, so selecting an opening or an Elo range in one
updates the others.

Built as a team of five for the [Data Visualization](https://lyondataviz.github.io/teaching/lyon1-m2/2025/)
course of the AI Master's at Université Claude Bernard Lyon 1. Context and design rationale: [about.html](about.html).

| | |
|---|---|
| **Data pipeline** | Python — PGN parsing, Parquet intermediate storage, one builder per visualization producing the JSON the front end reads |
| **Front end** | D3.js, plain JavaScript (an abstract `Visualization` base class, one subclass per chart), no framework |
| **Dataset** | Lichess standard rated games, 2013 sample (engine evaluations exist for ~6% of games) |

## Contributors

+ [Dorian TONNIS](https://www.linkedin.com/in/dorian-tonnis/)
+ [Jessica NDIAYE](https://www.linkedin.com/in/ndiaye-jessica-a451592b6/)
+ [Maxime ANTOINE](https://www.linkedin.com/in/maxime-antoine-pro/)
+ [Mustapha EL ABRIDI](https://www.linkedin.com/in/mustapha-el-abridi-987a23254/)
+ [Salim CHABCHOUB](https://www.linkedin.com/in/salim-chabchoub-a6200b224/)

## Project Structure

```text
chess-viz/
├── css/                  # Application CSS styles
├── data/                 # Final datasets used by the visualizations
├── data_processing/      # Python scripts for data parsing and generation
├── img/                  # Images and graphical assets
├── js/                   # JavaScript files (D3.js & front-end logic)
├── index.html            # Main visualization page
├── about.html            # Project context, problem statement and explanations
├── readme.md             # This file
```


## Data Processing (`data_processing/`)

This directory contains the **entire data processing pipeline**, from raw game files to the final JSON files consumed by D3.js.

```text
data_processing/
├── main.py               # Entry point of the data processing pipeline
├── parser/               # PGN parsing and game handling
├── parsed/               # Intermediate data (Parquet format)
├── builder/              # Aggregated dataset construction
│   ├── base.py           # Base class for all builders
│   ├── registry.py       # Central builder registry
│   ├── openings.py       # Opening-related logic
│   └── builders/         # Visualization-specific builders
├── json/                 # Final JSON outputs for the front-end
```

### `parser/`

* Loading and parsing Lichess PGN files
* Extraction of openings, results, ELO ratings, and player colors
* Data normalization and cleaning

### `builders/`

Each builder corresponds to **a specific visualization**:

* `opening_accuracy_heatmap_builder.py`
* `opening_explorer_builder.py`
* `popularity_builder.py`

These scripts generate the JSON files consumed by D3.js.



## Data (`data/`)

**Ready-to-use datasets** for the front-end visualizations.

```text
data/
├── accuracy.json
├── openingExplorer.json
└── popularity.json
```

Each file corresponds to a specific visualization.


## Front-end (`js/`)

This directory contains **all interactive and graphical logic**, built using **D3.js**.

```text
js/
├── Visualization.js                 # Abstract base class for all visualizations
├── PopularityVisualization.js       # Opening popularity vs win rate
├── AccuracyVisualization.js         # Accuracy heatmap
├── OpeningExplorerVisualization.js  # Interactive opening exploration
├── OpeningExplorerState.js          # Global state and filters management
├── Chessboard.js                    # Chessboard rendering
├── openings.js                      # Static opening-related data
└── script.js                        # JavaScript entry point
```

### Architecture

* `Visualization.js` defines:

  * SVG structure
  * axis management
  * tooltips
  * transitions
* Each visualization inherits from this base class
* All visualizations are **linked through shared filters**



## Styles (`css/`)

```text
css/
├── style.css          # Global styles
├── chessboard.css     # Chessboard-specific styles
└── about.css          # Project presentation page styles
```



## Assets (`img/`)

```text
img/
└── pieces/            # Chess piece images used on the board
```



## Data Flow

```text
Lichess PGN
   ↓
Parser (Python)
   ↓
Builders (aggregation)
   ↓
JSON files
   ↓
D3.js Visualizations
```



## Design Choices

* Clear separation between **data processing** and **visualization**
* Reproducible and modular processing pipeline
* Linked visualizations to support interactive exploration
* Statistical filtering (minimum number of games) to reduce noise



# Movie Search Engine

A semantic search engine for movie plots using SentenceTransformers (all-MiniLM-L6-v2) model. This project allows users to search for movies based on natural language queries by computing semantic similarity between the query and movie plot descriptions.

## Features

- **Semantic Search**: Uses advanced NLP models to understand the meaning behind queries
- **Cosine Similarity**: Implements cosine similarity for accurate relevance scoring
- **Easy to Use**: Simple Python API for searching movies
- **Extensible**: Can be easily extended to work with larger movie datasets

## Project Structure

```
movie-search-assignment/
├── tests/test_movie_search.py  # Unit tests
├── movie_search.py             # Main search implementation
├── movies.csv                  # Sample movie dataset
├── requirements.txt            # Python dependencies
├── README.md                   # This file
└── venv/                       # Virtual environment (created during setup)
```

## Setup Instructions

### Prerequisites

- Python 3.9 or higher
- pip package manager

### Installation

1. **Clone or download this repository**
   ```bash
   cd movie-search-assignment
   ```

2. **Create and activate a virtual environment**
   ```bash
   python3 -m venv venv
   source venv/bin/activate  # On macOS/Linux
   # or
   venv\Scripts\activate     # On Windows
   ```

3. **Install required packages**
   ```bash
   pip install -r requirements.txt
   ```

## Usage

### Basic Usage

```python
from movie_search import search_movies

# Search for movies
results = search_movies("spy thriller in Paris", top_n=3)
print(results)
```

### Command Line Usage

Run the script directly to see a demo:

```bash
python movie_search.py
```

This will demonstrate searching for "spy thriller in Paris" and display the results.

### API Reference

#### `search_movies(query, top_n=5)`

Search for movies based on a natural language query.

**Parameters:**
- `query` (str): The search query describing the type of movie you're looking for
- `top_n` (int, optional): Number of top results to return. Default is 5.

**Returns:**
- `pd.DataFrame`: DataFrame containing columns:
  - `title`: Movie title
  - `plot`: Movie plot description
  - `similarity`: Similarity score (0-1, higher is more relevant)

**Example:**
```python
results = search_movies("romantic comedy in New York", top_n=2)
print(f"Top result: {results.iloc[0]['title']}")
print(f"Similarity: {results.iloc[0]['similarity']:.4f}")
```

## Testing

Run the unit tests to verify the implementation:

```bash
python -m unittest tests/test_movie_search.py -v
```

The tests verify:
- Correct output format (DataFrame with expected columns)
- Proper number of results returned
- Similarity scores are in valid range (0-1)
- Search relevance (results contain query-related terms)

## Example Output

```
Search results for: 'spy thriller in Paris'
              title                                               plot  similarity
0         Spy Movie  A spy navigates intrigue in Paris to stop a t...    0.769684
1  Romance in Paris  A couple falls in love in Paris under romant...    0.388030
2      Action Flick  A high-octane chase through New York with exp...    0.256777

Top result: Spy Movie
Similarity score: 0.7697
```

## How It Works

1. **Data Loading**: Loads movie data from `movies.csv` containing titles and plot descriptions
2. **Embedding Generation**: Uses SentenceTransformers' `all-MiniLM-L6-v2` model to convert movie plots into numerical embeddings
3. **Query Processing**: Converts the search query into an embedding using the same model
4. **Similarity Calculation**: Computes cosine similarity between query embedding and all movie embeddings
5. **Ranking**: Returns top-N movies sorted by similarity score

## Technical Details

- **Model**: `all-MiniLM-L6-v2` - A lightweight, fast sentence transformer model
- **Similarity Metric**: Cosine similarity for measuring semantic similarity
- **Dependencies**: 
  - `sentence-transformers`: For generating embeddings
  - `pandas`: For data manipulation
  - `scikit-learn`: For cosine similarity calculation
  - `numpy`: For numerical operations

## Dataset

The included `movies.csv` contains a sample dataset with:
- **Spy Movie**: A spy navigates intrigue in Paris to stop a terrorist plot
- **Romance in Paris**: A couple falls in love in Paris under romantic circumstances
- **Action Flick**: A high-octane chase through New York with explosions

You can extend this by adding more movies to the CSV file with `title` and `plot` columns.

## Performance

The model provides good semantic understanding while maintaining fast search speeds. The `all-MiniLM-L6-v2` model is optimized for:
- Speed: Fast inference times
- Accuracy: Good semantic similarity detection
- Size: Lightweight model suitable for local deployment

## Contributing

To extend this project:
1. Add more movies to `movies.csv`
2. Experiment with different SentenceTransformer models
3. Implement additional similarity metrics
4. Add more sophisticated preprocessing

## License

This project is created for educational purposes as part of an AI Systems Development assignment.
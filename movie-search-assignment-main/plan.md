# Movie Search Engine Assignment Plan

## Objective
Build a semantic search engine for movie plots using SentenceTransformers (all-MiniLM-L6-v2).

## Deliverables
- A GitHub repository containing your completed notebook and required files.

## Resources Provided
- Template code and dataset: https://github.com/srinidhi151/AI-Systems-Development–IIIT-Naya-Raipur/blob/main/Assignment-1/movie_search.py
- Template GitHub repository: https://github.com/srinidhi151/AI-Systems-Development–IIIT-Naya-Raipur/blob/main/Assignment-1
- Unit tests: Included in the template repository (tests/test_movie_search.py)

## Tasks

### Task 1: Set Up Project Environment
<task_status>
[x]: DONE
</task_status>
- Create virtual environment
- Download template files from GitHub repository
- Set up project structure

### Task 2: Install Dependencies
<task_status>
[x]: DONE
</task_status>
- Create requirements.txt with necessary packages
- Install sentence-transformers, pandas, scikit-learn

### Task 3: Implement Movie Search Engine
<task_status>
[x]: DONE
</task_status>
- Load movies.csv into pandas DataFrame
- Create embeddings using all-MiniLM-L6-v2
- Implement search_movies(query, top_n) using cosine similarity
- Test with query "spy thriller in Paris"

### Task 4: Create Documentation
<task_status>
[x]: DONE
</task_status>
- Update README.md with project overview, setup instructions, testing, and usage example

### Task 5: Verify with Unit Tests
<task_status>
[x]: DONE
</task_status>
- Run tests/test_movie_search.py
- Fix any errors until all tests pass

## Expected Repository Structure
```
movie-search-assignment/
├── tests/test_movie_search.py
├── movie_search.py
├── movies.csv
├── requirements.txt
├── README.md
├── .gitignore
```
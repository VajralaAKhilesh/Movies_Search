# 🎬 Movie Semantic Search Engine

This repository contains my solution for building a **semantic search system** on movie plot summaries. 
The project allows users to type natural language queries (e.g., *"spy thriller in Paris"*) and get back 
the most relevant movies based on their plots.

---

## 🔎 Overview

This project shows how to implement a **semantic search engine** using modern NLP techniques. 
Instead of relying on keyword matching, the system understands the meaning of queries and retrieves 
movies with semantically related plots.

The core components are:
- **SentenceTransformers** (`all-MiniLM-L6-v2`) for generating vector embeddings of plots  
- **Cosine similarity** to compare query and plot embeddings  
- **Pandas** for data handling and result formatting  

---

## ✨ Key Features

- Retrieves the **top-N most relevant movies** for any query  
- Uses **semantic similarity** instead of keyword search  
- Returns results with similarity scores  
- Includes unit tests for validation  
- Clean and well-commented implementation  

---

## ⚙️ Setup Instructions

1. Clone the repository:
   ```bash
   git clone <your-repository-url>
   cd movie-search-assignment
   ```

2. Create and activate a virtual environment:
   - On **Windows**:
     ```bash
     python -m venv venv
     venv\Scripts\activate
     ```
   - On **macOS/Linux**:
     ```bash
     python -m venv venv
     source venv/bin/activate
     ```

3. Install dependencies:
   ```bash
   pip install -r requirements.txt
   ```

4. Run the notebook:
   ```bash
   jupyter notebook movie_search_solution.ipynb
   ```

---

## 📂 Repository Structure

```
movie-search-assignment/
├── movie_search.py              # Main Python module with functions
├── movie_search_solution.ipynb  # Jupyter notebook with explanation
├── movies.csv                   # Dataset with titles and plots
├── requirements.txt             # Python dependencies
├── README.md                    # Project documentation
└── tests/
    └── test_movie_search.py     # Unit tests
```

---

## 🧪 Testing

Run the unit tests to confirm everything works:

```bash
python -m unittest tests/test_movie_search.py -v
```

The tests verify:
- Correct DataFrame format and column names  
- Proper handling of the `top_n` parameter  
- Valid similarity scores (0–1)  
- Relevance of search results  

---

## 🚀 Usage

### From the Notebook
Open `movie_search_solution.ipynb` and execute all cells.

### From the Python Module
```python
from movie_search import search_movies

results = search_movies("spy thriller in Paris", top_n=3)
print(results)
```

### Example Output
```
                title                plot                              similarity
0           Spy Movie  A spy navigates intrigue in Paris...             0.845
1    Romance in Paris  A love story unfolds in the city...             0.432
2        Action Flick  A high-octane chase in New York...              0.321
```

---

## 🛠️ How It Works

1. Convert all movie plots into embeddings using **all-MiniLM-L6-v2**  
2. Encode the search query into the same vector space  
3. Compute **cosine similarity** between query and plots  
4. Rank results and return the top-N movies  

---

## ✅ Requirements Met

- Semantic search using SentenceTransformers  
- Embeddings generated with `all-MiniLM-L6-v2`  
- Jupyter notebook with full explanation  
- Implemented `search_movies(query, top_n)`  
- All tests passing successfully  
- Clean code & documentation  
- GitHub repo structure followed  

---

## ✍️ Author

Developed as part of the **AI Systems Development** course at IIIT Naya Raipur.

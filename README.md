# 🍿 Movie Search Engine

A semantic movie search tool that leverages **SentenceTransformers (`all-MiniLM-L6-v2`)** to let you search movies by meaning rather than keywords. It computes embeddings for both movie plots and user queries, then ranks results using cosine similarity.

---

## 🔑 Features
- **Semantic Query Support** – Understands natural language search  
- **Cosine Similarity Ranking** – Retrieves most relevant matches  
- **Developer Friendly** – Simple Python API + CLI usage  
- **Customizable** – Add your own datasets easily  

---

## 📂 Project Structure
```
movie-search-assignment/
│
├── movie_search.py             # Main search functionality
├── movies.csv                  # Example dataset
├── requirements.txt            # Dependencies
├── tests/test_movie_search.py  # Unit tests
├── README.md                   # Documentation
└── venv/                       # Virtual environment (ignored in git)
```

---

## ⚙️ Setup

### Requirements
- Python 3.9+
- pip

### Installation
```bash
# clone repo and cd into folder
cd movie-search-assignment

# create virtual environment
python3 -m venv venv
source venv/bin/activate   # macOS/Linux
venv\Scripts\activate    # Windows

# install packages
pip install -r requirements.txt
```

---

## 🚀 Usage

### Python Example
```python
from movie_search import search_movies

results = search_movies("action movie in New York", top_n=3)
print(results)
```

### CLI Example
```bash
python movie_search.py
```

---

## 📘 Function Reference

**`search_movies(query, top_n=5)`**  
- **query** *(str)*: description of desired movie  
- **top_n** *(int)*: number of results (default 5)  

**Returns:** pandas DataFrame with:  
- `title`  
- `plot`  
- `similarity`  

---

## 🧪 Testing
Run the tests to validate:
```bash
python -m unittest tests/test_movie_search.py -v
```

Covers:  
- DataFrame structure  
- Valid similarity range (0–1)  
- Correct result count  
- Query relevance  

---

## 📊 Sample Output
```
Query: 'action movie in New York'

              title                                               plot  similarity
0      Action Flick  A high-octane chase through New York with exp...    0.812341
1         Spy Movie  A spy navigates intrigue in Paris to stop a t...    0.321441
2  Romance in Paris  A couple falls in love in Paris under romant...    0.278902
```

---

## 🛠️ How It Works
1. Load dataset from CSV  
2. Generate embeddings with transformer model  
3. Encode query into embedding  
4. Compare with cosine similarity  
5. Return ranked list  

---

## 📦 Dependencies
- sentence-transformers  
- pandas  
- scikit-learn  
- numpy  

---

## 🎬 Dataset
The provided dataset includes:
- **Spy Movie** – Spy thriller in Paris  
- **Romance in Paris** – Love story in Paris  
- **Action Flick** – High-speed action in New York  

Extend by editing `movies.csv`.

---

## ⚡ Performance
- Lightweight model, optimized for speed  
- Accurate enough for semantic similarity tasks  
- Runs locally without requiring heavy compute  

---

## 🤝 Contribution
Enhancements are encouraged! Add movies, switch to bigger models, or try new similarity metrics.  

---

## 📜 License
This repository was created for **AI Systems Development coursework** and is meant for **learning purposes**.

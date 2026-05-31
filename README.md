# Boolean Information Retrieval System – From Scratch

This project implements a Boolean retrieval system from scratch using an inverted index. The system supports single-term queries as well as AND/OR Boolean operators over a document collection.

## Project Overview

- **Goal**: Build a search engine that retrieves documents based on Boolean queries
- **Approach**: Inverted index (hash table mapping terms → posting lists of document IDs)
- **Supported Operations**: Single-term, AND, OR
- **Query Processing**: Multiple terms are treated with AND by default

## Sample Document
![Sample Data](images/sample.png)
## Inverted Index Construction

```python
inverted_index = defaultdict(set)

for doc_id, doc in enumerate(documents):
    for token in preprocess(full_text):
        inverted_index[token].add(doc_id)
```

- Each token maps to a set of document IDs where it appears
- Posting lists are sorted to improve merge performance for Boolean operations


### Example Index Entries (after preprocessing)
![Example Index Entries](images/tokenizer.png)

## Query Processing

The system supports three types of queries:

### 1. Single-Term Query
- Retrieve the posting list for that term directly from the inverted index
- Return all document IDs containing the term

### 2. AND Query
- Retrieve posting lists for each term
- Return the **intersection** of all sets (documents containing ALL terms)

### 3. OR Query
- Retrieve posting lists for each term
- Return the **union** of all sets (documents containing ANY term)

### Multiple Terms (Default)
- If no explicit operator is provided, multiple terms are treated with **AND**

![search](images/search.png)

## Output

For each search query, the system displays:
- Document IDs matching the query
- Document titles (for better readability)

![Output](images/results.png)

## Limitations 

- **No NOT operator** – Cannot exclude terms
- **No complex nested queries** – Multiple operators combined are not supported
- **No stop-word removal** – Common words are kept as tokens
- **No stemming** – Different word forms are treated as separate terms
- **No ranking** – Results are not ordered by relevance (Boolean retrieval only)


## Files

- `IR_phase1.pdf` – Full project report (in Farsi)

## Requirements

- Python 3.x
- Default data structures (dict, set, list)


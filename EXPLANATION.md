# How Video Summarization Works

## LSA Algorithm Explanation

### 1. **Term-Document Matrix Creation**
```
        Sentence 0  Sentence 1  Sentence 2  Sentence 3
word1      2          0          1          0
word2      1          3          1          2
word3      0          1          2          1
...
```

Each cell represents how many times a word appears in a sentence.

### 2. **TF-IDF Weighting**
- **TF (Term Frequency)**: How often a word appears in a sentence
- **IDF (Inverse Document Frequency)**: How rare/important a word is across all sentences
- Rare words (like "quantum", "algorithm") get higher weights
- Common words (like "the", "is") get lower weights

### 3. **Singular Value Decomposition (SVD)**
- Breaks down the matrix into semantic concepts
- Identifies hidden relationships between words and sentences
- Finds sentences that are most representative of the main topics

### 4. **Sentence Ranking**
- Scores each sentence based on:
  - **Semantic importance**: How well it represents main concepts
  - **Term frequency**: How many important words it contains
  - **Topic relevance**: How central it is to the main themes

### 5. **Selection**
- Picks top N sentences (where N = target summary size)
- These sentences best represent the entire video content

## Example Workflow

```
Original Video (10 minutes):
- 500 subtitle entries
- ~200 sentences

Step 1: Extract Text
"(0) Welcome to this tutorial. (1) Today we'll learn Python. (2) Python is easy..."

Step 2: NLP Preprocessing
- Tokenize: ["Welcome", "to", "this", "tutorial", ...]
- Stem: ["welcom", "to", "this", "tutori", ...]
- Remove stop words: ["Welcome", "tutorial", ...]

Step 3: LSA Analysis
- Create matrix: words × sentences
- Apply SVD: Find semantic concepts
- Rank sentences: Score each sentence

Step 4: Select Important Sentences
Top 5 sentences selected:
- Sentence 12: "Python is a powerful programming language"
- Sentence 45: "We'll learn about functions and classes"
- Sentence 78: "Let's create our first program"
- Sentence 120: "Here's how to handle errors"
- Sentence 156: "That's the end of our tutorial"

Step 5: Map to Time
- Sentence 12 → 00:00:30 - 00:00:35
- Sentence 45 → 00:02:15 - 00:02:20
- Sentence 78 → 00:04:30 - 00:04:40
- Sentence 120 → 00:06:50 - 00:07:00
- Sentence 156 → 00:09:30 - 00:09:40

Step 6: Extract Video Clips
- Extract 5 video segments from original video
- Concatenate them together
- Output: 60-second summary video
```




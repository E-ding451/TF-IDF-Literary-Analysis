# TF-IDF Literary Text Analysis

## Overview
This project applies Term Frequency-Inverse Document Frequency (TF-IDF), a natural language processing (NLP) technique, to analyze and compare vocabulary across literary texts obtained from Project Gutenberg.

The aim of this project was to identify characteristic vocabulary within individual documents, investigate differences in word usage across literary works, and evaluate how the size and composition of a document corpus influence TF-IDF results.

Three literary works were used throughout the analysis:
- *The Prince* — Niccolò Machiavelli
- *The Metamorphosis* — Franz Kafka
- *The Adventures of Sherlock Holmes* — Arthur Conan Doyle

The initial analysis compared the first two books before introducing a third document to investigate the effect of expanding the corpus.

## Technologies
- Python
- Pandas
- NumPy
- Regular Expressions (RegEx)
- Matplotlib
- Jupyter Notebook

## Methodology

### Data Collection and Text Preprocessing
- Obtained plaintext versions of the selected literary works from Project Gutenberg.
- Removed supplementary material, including bibliographic and licensing information, using document start and end markers.
- Replaced punctuation with whitespace using regular expressions.
- Converted all text to lowercase to ensure consistent token representation.
- Tokenized each document by splitting the cleaned text into individual words.

### Word-Document Matrix
- Calculated word occurrence counts for each document using Pandas.
- Constructed a word-document matrix in which each row represented a unique term and each column represented a literary work.
- Replaced missing entries with zeros to represent terms absent from individual documents.

### TF-IDF Implementation

TF-IDF was implemented from scratch using Pandas and NumPy without relying on prebuilt NLP vectorization tools.

- **Term Frequency (TF):** Calculated the relative frequency of each term within a document by dividing its occurrence count by the total number of tokens. This normalized word frequencies across documents of different lengths.
- **Inverse Document Frequency (IDF):** Calculated the importance of each term based on the number of documents in which it appeared, using the specified logarithmic weighting formula.
- **TF-IDF:** Multiplied term frequency by inverse document frequency to generate numerical representations of each document's vocabulary.

### Corpus Expansion
- Conducted an initial TF-IDF analysis using *The Prince* and *The Metamorphosis*.
- Identified limitations associated with the specified IDF formula when applied to a small corpus.
- Introduced *The Adventures of Sherlock Holmes* as a third document and repeated the analysis.
- Compared the resulting TF-IDF distributions and characteristic vocabulary before and after expanding the corpus.

## Results

### Term Frequency Analysis
- The most frequently occurring words across documents were predominantly common English words, such as "the," "and," "to," and "of."
- Raw word counts and normalized term frequencies provided limited information about the distinctive content of each literary work.
- Comparing differences in term frequency revealed vocabulary associated with individual documents.

| Literary Work | Examples of Characteristic Vocabulary |
|---|---|
| The Prince | Men, Castruccio |
| The Metamorphosis | Gregor, Sister, Room |

These differences reflected elements of each book's subject matter, characters, and setting.

### Initial TF-IDF Analysis

The IDF formula used in this project was:

$$IDF(t,D)=\ln\left(\frac{N}{1+n_t}\right)$$

Where:
- N represents the total number of documents.
- n_t represents the number of documents containing the term.

With only two documents, terms unique to one document received an IDF value of zero, while terms appearing in both documents received negative IDF values.

Consequently, many terms received identical TF-IDF scores of zero, making it difficult to identify the most characteristic vocabulary within each book.

### Expanded Corpus Analysis

After introducing *The Adventures of Sherlock Holmes*, terms unique to individual documents received positive IDF values.

| Document Frequency | Two-Document Corpus | Three-Document Corpus |
|---|---:|---:|
| Appears in one document | 0.000 | 0.405 |
| Appears in two documents | -0.405 | 0.000 |
| Appears in three documents | N/A | -0.288 |

The expanded corpus produced more informative TF-IDF rankings, allowing vocabulary associated with each book's characters, settings, and subject matter to emerge.

These findings demonstrate that a term's usefulness in distinguishing documents depends not only on its frequency within an individual document but also on its distribution throughout the corpus.

## Limitations and Future Work

The relatively small corpus limited the variation in document frequency and the effectiveness of the specified IDF formula. Additionally, TF-IDF evaluates individual terms without considering word order, semantic meaning, or surrounding context.

Future work could expand the corpus to include additional literary works across different genres, experiment with alternative IDF formulations, and incorporate preprocessing techniques such as stopword removal, stemming, and lemmatization.

Additional applications could include:
- Measuring document similarity using cosine similarity.
- Applying bigram and trigram analysis to identify meaningful phrases.
- Comparing individual chapters to investigate changes in vocabulary and themes throughout a book.
- Applying document clustering and classification techniques using TF-IDF vectors.

## How to Run

1. Install Python and Jupyter Notebook or JupyterLab.
2. Install the required libraries:

   `pip install pandas numpy matplotlib`

3. Download plaintext versions of the three literary works from Project Gutenberg.
4. Place the text files in the appropriate project directory.
5. Open the Jupyter Notebook and run all cells sequentially to reproduce the text preprocessing, TF-IDF calculations, and visualizations.

## References

- Project Gutenberg. https://www.gutenberg.org/
- Machiavelli, N. *The Prince*.
- Kafka, F. *The Metamorphosis*.
- Doyle, A. C. *The Adventures of Sherlock Holmes*.
- Pandas Documentation. https://pandas.pydata.org/docs/
- NumPy Documentation. https://numpy.org/doc/
- W3Schools Python Tutorial. https://www.w3schools.com/python/

# NLP Context-Free Grammar (CFG) Parser

An Artificial Intelligence script that parses English sentences, determines their syntactic structure using Context-Free Grammar (CFG) logical formalism, and autonomously extracts contextual Noun Phrases from natural language statements.

## Overview
A core challenge in Natural Language Processing (NLP) is parsing—determining the hierarchical syntactic and structural layout of a sentence. This hierarchical understanding enables intelligent systems to systematically comprehend semantic clauses and iteratively extract meaningful targets out of sentences, such as noun chunks.

This project implements a robust Context-Free Grammar rule-engine and integrates with Python's Natural Language Toolkit (`nltk`) to evaluate English sentences based on complex deterministic terminal configurations. 

## Features
- **Syntactic Tree Mapping**: Generates a standard S-expression Subtree mapping terminal tokens to high-level nodes (NP, VP, Adv, Adj).
- **Noun Phrase Chunking**: Leverages Subtrees to formally target and extract embedded Noun Phrase (NP) chunks containing no supplementary sub-embedded NPs.
- **Dynamic Preprocessing**: Dynamically tokenizes and standardizes alphanumeric terminal inputs.

## Representation Output
```text
$ python parser.py
Sentence: Holmes sat dynamically in the red armchair.
             S                                                    
   __________|______________________________________               
  |                                                 VP            
  |           ______________________________________|___           
  NP         |          |                               PP        
  |          |          |                            ___|___       
  N          V         Adv                          P       NP    
  |          |          |                           |       |      
holmes      sat    dynamically                      in   armchair 

Noun Phrase Chunks
holmes
armchair
```

## Dependencies
* Python 3.x
* [`nltk`](https://www.nltk.org/) (Natural Language Toolkit)

Install the required tokenizers and libraries:
```bash
pip install -r requirements.txt
```
*(Note: Upon first execution, the NLTK tokenizer packages `punkt` and `punkt_tab` will automatically be flagged for download).*

## Usage
Simply run the python parsing script. You can enter an English sentence via the standard input stream prompt, or you can leverage the `sentences` directory to test batch phrases.

```bash
python parser.py
```

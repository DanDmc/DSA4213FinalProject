# Financial News Sentiment and Weekly Stock-Return Forecasting: A Cross-Market Evaluation of FinBERT

## Overview
This project seeks to evaluate FinBERT's sentiment classification performance and downstream utility holistically through the explorations of three lenses: 
1. Benchmarking FinBERT's performance in financial news sentiment classification against prompt-based LLM
2. Evaluating FinBERT's generalization to Asian financial news
3. Assessing the predictive value of FinBERT-derived sentiment for weekly stock returns across US and Asian markets

## Code Files

### Part 1: FinBERT vs Prompt-based LLM

**`FinBERT_Full_Finetuning.ipynb`**
- Fully fine-tunes pre-trained FinBERT on Financial PhraseBank dataset
- **Platform:** Google Colab (with GPU)
- Training data can be loaded from `phrasebank_train.csv`, `phrasebank_val.csv`, `phrasebank_test.csv` in data folder

**`prompt_LLM.ipynb`**
- Implements zero-shot, one-shot, and few-shot prompting strategies
- Uses local LLM (Ollama Gemma 3:4b) for sentiment prediction
- **Platform:** VSCode (local machine) - requires Ollama installation
- Prompt examples and test data can be loaded from `phrasebank_train.csv`, `phrasebank_val.csv`, `phrasebank_test.csv` in data folder

### Part 2: FinBERT Generalization to Asian News

**`FinBERT_Asian_Dataset_Evaluation.ipynb`**
- Evaluates fine-tuned FinBERT models on manually created Asian financial news dataset
- **Platform:** Google Colab
- Uses manual labeled Asian dataset from `Manual_Label_Asian_Dataset.xlsx`

### Part 3: Predictive Value for Stock Returns

**`headline_scraper.ipynb`**
- Scrapes financial news headlines from Google News RSS feeds
- Collects headlines for individual stocks over approximately one year
- **Platform:** Google Colab
- **Output:** CSV files saved to `data/headlines/` folder (one per company)

**`stock_prediction.ipynb`**
- Applies FinBERT to scraped headlines for sentiment scoring
- Aggregates weekly sentiment features and financial features for stocks from yahoo finance
- Runs correlational and predictive explorations
- Implements regression models to predict weekly stock returns using weekly sentiment index
- **Platform:** Google Colab
- Uses headlines from `data/headlines/` 


## Data Files
Located in `data/` folder:
- `phrasebank_train.csv`, `phrasebank_val.csv`, `phrasebank_test.csv` - Financial PhraseBank splits
- `Sentences_75Agree.txt` - Raw datafile
- `Manual_Label_Asian_Dataset.xlsx` - Manually created and labeled Asian financial news dataset
- `headlines/` - Folder containing scraped headline CSVs for each company
- `finbert_asian_predictions.xlsx`, `finbert_asian_predictions_errors.xlsx` - Model evaluation results
- `processed_news_with_sentiment.xlsx` - Headlines with sentiment scores
- `weekly_sentiment_market_features.xlsx` - Aggregated weekly sentiment data
- `prompting_predictions.csv` - LLM prompting results

## Setup Notes

**Important:** File paths in the notebooks are not standardized. You will need to update paths based on your environment:
- Google Colab notebooks may load data from GitHub clones or mounted Google Drive
- Local notebooks (VSCode) use local file paths
- Check and modify file paths at the beginning of each notebook before running

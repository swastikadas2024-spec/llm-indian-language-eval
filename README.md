# LLM Evaluation for Indian Languages

Evaluating the performance of large language models (LLMs) across 
four major Indian languages: Hindi, Tamil, Bengali, and Telugu.
## Key Finding
Llama 3.3 (70B) shows significant performance variation across Indian languages:
- Tamil: 100%
- Telugu: 100%
- Hindi: 80%
- Bengali: 40%
Bengali underperforms significantly, partly due to numeral representation 
differences (Bengali script numerals vs Arabic numerals).
## Methodology
- 5 questions per language (expanding to 50 in Phase 2)
- Questions cover general knowledge and Indian cultural knowledge
- Automated scoring based on answer matching
- Model tested: Meta Llama 3.3 70B via Groq API
## Tools Used
- Python, Google Colab
- Groq API (Llama 3.3 70B)
- Pandas, Matplotlib, Seaborn
##future add on
- Expand to 50 questions per language
- Add GPT-4o-mini and Mistral for comparison
- Fix scoring for Bengali numeral representations

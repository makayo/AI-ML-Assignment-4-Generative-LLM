# GPT-2 Text Generation with Hugging Face Transformers  
**Author:** MARK YOSINAO  
**Generative AI** — Language Modeling, Prompt Engineering, and Output Analysis

---

## Environment

- Python 3.11.3  
- Transformers 4.34.0  
- PyTorch 2.1.0  
- Jupyter Notebook  

---

## Project Overview

This project explores generative language modeling using GPT-2 from Hugging Face. The goal is to understand how different generation parameters—temperature, top-p (nucleus sampling), and max token length—affect the creativity, coherence, and diversity of AI-generated text. The entire workflow is implemented in a Jupyter Notebook using Hugging Face Transformers and PyTorch.

---

## Prompt

All experiments were conducted using the poetic prompt:  
**"The stars whispered secrets to the ocean"**  

This prompt was chosen for its abstract and imaginative tone, ideal for observing how generation parameters influence narrative style.

---

## Workflow Summary

### 1. Environment Setup  
- Installed Hugging Face `transformers` library  
- Verified PyTorch installation (CPU backend)  
- Imported GPT-2 model and tokenizer from Hugging Face Hub  

### 2. Model Loading  
- Loaded `gpt2` using `GPT2LMHeadModel` and `GPT2Tokenizer`  
- Initialized tokenizer and model into a text generation pipeline  

### 3. Text Generation Function  
- Defined a reusable `generate_text()` function  
- Accepted prompt, temperature, top-p, and max token length as inputs  
- Enabled `do_sample=True` for stochastic sampling  
- Returned decoded output from generated token sequence  

### 4. Temperature Experiment  
- Ran generation with temperature values: 0.2, 0.7, and 1.0  
- Observed how randomness affects word choice and tone  
- Compared outputs for coherence and creativity  

### 5. Max New Tokens Experiment  
- Tested output length using 50, 100, and 150 tokens  
- Evaluated pacing, completeness, and narrative drift  
- Noted how longer outputs allow deeper storytelling  

### 6. Top-p (Nucleus Sampling) Experiment  
- Ran generation with top-p values: 0.5, 0.9, and 1.0  
- Analyzed diversity of vocabulary and sentence structure  
- Compared focused vs. free-flowing outputs  

### 7. Output Analysis  
- Used consistent prompt across all experiments  
- Documented results in notebook and video walkthrough  
- Highlighted trade-offs between control and creativity  

---

## Results

- Temperature and top-p significantly influence tone and imagination  
- Lower values yield safe, repetitive outputs  
- Higher values increase creativity but reduce coherence  
- Max token length controls pacing and narrative complexity  
- Best balance observed at:
  - Temperature = 0.7  
  - Top-p = 0.9  
  - Max new tokens = 100  

---

## Conclusion

This project demonstrates how small changes in generation parameters can dramatically alter the behavior of a language model. By tuning temperature, top-p, and token length, we can guide GPT-2 to produce anything from structured prose to surreal poetry. The experiments offer insight into prompt engineering and the creative potential of generative AI.

# NVIDIA_project
**AIM** : An intelligent waste segregation and recycling assistant built with **retrieval-augmented generation (RAG)** and a local large language model.

## About
Many people are unsure where everyday items belong. Batteries, old phones, and medicines are easy to get wrong, and disposal rules vary between cities. EcoGuide AI provides clear, source-linked waste disposal guidance so users can sort items accurately and transparently.

## How It Works
1. **Vectorisation & Retrieval:** Each question is vectorised using **TF-IDF** and matched against **20 curated records** using **cosine similarity**.
2. **Context-Restricted Generation:** The top 3 matching records are fed into a prompt for **Llama 3.2** running locally on **Ollama**, restricted strictly to that retrieved context.
3. **Transparent Answers & Fallback:** Responses include source links. If Ollama is unavailable, the app returns a labelled knowledge-base fallback.
4. **Out-of-Scope Handling:** Questions outside the dataset are not guessed—the assistant points users to local municipal guidance instead.

## Knowledge Base
- **20 curated records** covering food waste, recyclables, and special/hazardous waste.
- Each record includes disposal guidance, keywords, and a source link.

## Example Queries
- **Vegetable peels** → Wet, biodegradable waste
- **Used battery** → Domestic hazardous / special-collection waste (not ordinary dry waste)
- **Old phone** → E-waste (with advice to delete personal data first)

## Tech Stack
- **Backend:** Python, Flask
- **Retrieval:** TF-IDF, cosine similarity
- **LLM:** Llama 3.2 via Ollama (local)

## Testing
Includes **5 automated tests** verifying:
- Dataset size (20 records)
- Battery retrieval
- Phone retrieval
- Food-scrap retrieval
- Presence of source links

*(All 5 tests pass.)*

## Limitations & Future Work
**Current limitations:**
- Small dataset (20 records)
- Keyword-based (TF-IDF) matching
- Disposal rules vary by city

**Planned improvements:**
- Semantic embeddings
- Verified local municipal rules
- Multilingual support
- Image recognition for waste items

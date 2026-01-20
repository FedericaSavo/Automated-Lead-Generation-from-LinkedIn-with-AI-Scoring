# Automated-Lead-Generation-from-LinkedIn-with-AI-Scoring

<img width="1054" height="441" alt="Screenshot 2026-01-20 alle 13 19 06" src="https://github.com/user-attachments/assets/cf9a276d-d26c-425c-a157-6bcbc7c2fe15" />

## Overview
This project automates lead generation by combining **Google Search**, **LinkedIn profiles**, and **AI-based scoring**. Using an n8n workflow, it performs daily searches based on a static keyword, processes the results, scores leads for relevance and stores them in an Airtable database.

---

## Features
- Daily automated lead search based on a keyword.  
- Google Search API integration to find LinkedIn profiles matching the keyword.  
- AI processes and formats profile data.  
- AI generates a **relevance score (0–5)** indicating how closely each profile matches the keyword.  
- Leads, including score and formatted data, are saved in an **Airtable** table.  
- Fully automated pipeline from search to database update.

---

## Technologies Used
- **n8n** – automation workflow engine  
- **Google Search API** – targeted profile search  
- **AI / NLP** – process and score profile data  
- **Airtable API** – store leads in structured tables  

---

## How It Works
1. **Trigger**: The workflow runs daily via n8n scheduler.  
2. **Search Profiles**: Google Search API is used to find LinkedIn profiles related to the keyword.  
3. **Process Data with AI**:  
   - Extract relevant information from profiles.  
   - Format data for Airtable.  
   - Assign a relevance score (0–5) based on similarity to the keyword.  
4. **Store Leads**: Save all processed data, including the AI score, in Airtable.  



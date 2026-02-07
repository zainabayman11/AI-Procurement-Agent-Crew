# AI Procurement Agent Crew 🤖

## Overview
This project demonstrates how to build a multi-agent system using **CrewAI** to automate procurement research.  
The agents collaborate to:
1. Suggest search queries for products.
2. Perform web searches across e-commerce websites.
3. Scrape product details (price, specs, discounts).
4. Generate a professional procurement report in HTML.

## Features
- Built with [CrewAI](https://github.com/joaomdmoura/crewai) and [AgentOps](https://app.agentops.ai).
- Integrates **Tavily** for search and **ScrapeGraph** for web scraping.
- Produces structured JSON outputs for each step.
- Final report styled with **Bootstrap** for readability.

## Project Flow
1. **Search Queries Agent** → generates product-specific queries.
2. **Search Engine Agent** → collects product pages.
3. **Web Scraping Agent** → extracts product details.
4. **Report Author Agent** → compiles findings into an HTML report.

## Example Use Case
Procurement team at *Rankyx* company wants to buy a **coffee machine** for the office.  
The crew agents:
- Generate queries in English targeting Amazon, Jumia, Noon.
- Collect product pages with confidence scores.
- Extract product specs and prices.
- Produce a procurement report with recommendations.

## Requirements
- Python 3.12+
- Google Colab or local environment
- API keys:
  - `OPENAI_API_KEY`
  - `AGENTOPS_API_KEY`
  - `tvly-search`
  - `scrapegraph`

## Installation
```bash
pip install crewai[tools,agentops]==0.114.0
pip install tavily-python scrapegraph-py

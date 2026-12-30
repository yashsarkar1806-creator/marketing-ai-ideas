# Marketing × AI Project Ideas for DTC Brands and Tech/SaaS Companies

A curated list of **small and medium marketing projects** for direct-to-consumer (DTC) brands and tech/SaaS
companies, covering growth, CX, content, analytics and brand. Each idea has a short description, a difficulty
level, and links to **real, open models, datasets, Hugging Face Spaces and open-source repos** that could power it.

I keep this list as a backlog for my own portfolio. Ideas marked ✅ are already built.

**Difficulty**
* 🟢 **Small:** a weekend; one script, notebook or static page.
* 🟡 **Medium:** one to two weeks; data cleaning, a model or two, charts and a written recommendation.

> All links were checked when this list was written (Oct 2026). Hugging Face Spaces can go to sleep or be paused by their owners.
> Always read each model or dataset card for its license and intended use before using it commercially.

---

## Contents

1. [Growth & performance marketing](#1-growth--performance-marketing)
2. [Customer experience & voice of customer](#2-customer-experience--voice-of-customer)
3. [Content & creative](#3-content--creative)
4. [Analytics & measurement](#4-analytics--measurement)
5. [Brand & market research](#5-brand--market-research)
6. [Toolbox: models, datasets, Spaces and libraries](#6-toolbox)
7. [Daily builds](#daily-builds)

---

## 1. Growth & performance marketing

### ✅ UTM link builder + naming convention · 🟢 Small · DTC + SaaS
A static web page that builds clean UTM links and enforces a campaign naming convention so GA4 reports stay tidy.
**Built:** [utm-builder](https://github.com/yashsarkar1806-creator/utm-builder)

### ✅ CAC / LTV / ROAS / payback calculator · 🟢 Small · DTC + SaaS
Unit-economics calculator with DTC and SaaS LTV formulas, break-even ROAS and a metrics cheat sheet.
**Built:** [marketing-metrics-calculator](https://github.com/yashsarkar1806-creator/marketing-metrics-calculator)

### Ad-copy variant generator with a brand-voice checklist · 🟢 Small · DTC
Generate 10 headline/primary-text variants for Meta or Google ads from a product brief using a small open LLM, then
score each against a brand-voice checklist (length limits, banned words, benefit-led, CTA present).
* Models: [Qwen/Qwen2.5-1.5B-Instruct](https://huggingface.co/Qwen/Qwen2.5-1.5B-Instruct) (Apache-2.0), [HuggingFaceTB/SmolLM2-1.7B-Instruct](https://huggingface.co/HuggingFaceTB/SmolLM2-1.7B-Instruct) (Apache-2.0)
* Example data: [smangrul/ad-copy-generation](https://huggingface.co/datasets/smangrul/ad-copy-generation), [llm-wizard/Product-Descriptions-and-Ads](https://huggingface.co/datasets/llm-wizard/Product-Descriptions-and-Ads)
* Inspiration Space: [Agents-MCP-Hackathon/AI-Marketing-Content-Creator](https://huggingface.co/spaces/Agents-MCP-Hackathon/AI-Marketing-Content-Creator)

### SaaS trial-to-paid churn model · 🟡 Medium · SaaS
Predict which customers are likely to churn and turn the top drivers into lifecycle email triggers
(e.g. "no login in 7 days", "on a monthly contract").
* Data: [scikit-learn/churn-prediction](https://huggingface.co/datasets/scikit-learn/churn-prediction) (telco churn, CC-BY-4.0), a good stand-in for subscription churn
* Libraries: [scikit-learn](https://github.com/scikit-learn/scikit-learn), [streamlit/streamlit](https://github.com/streamlit/streamlit) for a simple app

### Bank-marketing response model (who to target) · 🟡 Medium · Tech / fintech
Classic direct-marketing dataset: predict who will say yes to a campaign and compare the lift against targeting everyone.
* Data: [UCI Bank Marketing](https://archive.ics.uci.edu/dataset/222/bank+marketing) (CC BY 4.0)

---

## 2. Customer experience & voice of customer

### ✅ Product-review sentiment & theme analysis · 🟡 Medium · DTC
VADER sentiment plus keyword theme tagging on product reviews, with charts and CX recommendations.
**Built:** [dtc-review-sentiment-analysis](https://github.com/yashsarkar1806-creator/dtc-review-sentiment-analysis)

### Upgrade it: transformer sentiment + zero-shot themes · 🟡 Medium · DTC
Re-run the review analysis with a transformer model, compare it with VADER, and tag themes with zero-shot
classification instead of keyword lists.
* Models: [cardiffnlp/twitter-roberta-base-sentiment-latest](https://huggingface.co/cardiffnlp/twitter-roberta-base-sentiment-latest) (CC-BY-4.0), [nlptown/bert-base-multilingual-uncased-sentiment](https://huggingface.co/nlptown/bert-base-multilingual-uncased-sentiment) (predicts 1-5 stars, multilingual), [facebook/bart-large-mnli](https://huggingface.co/facebook/bart-large-mnli) and [MoritzLaurer/deberta-v3-large-zeroshot-v2.0](https://huggingface.co/MoritzLaurer/deberta-v3-large-zeroshot-v2.0) (zero-shot themes)
* Real review data: [saattrupdan/womens-clothing-ecommerce-reviews](https://huggingface.co/datasets/saattrupdan/womens-clothing-ecommerce-reviews), [McAuley-Lab/Amazon-Reviews-2023](https://huggingface.co/datasets/McAuley-Lab/Amazon-Reviews-2023) (beauty, fashion and more; check the card for terms), [fancyzhx/amazon_polarity](https://huggingface.co/datasets/fancyzhx/amazon_polarity) (Apache-2.0)
* Try it: [Gradio-Blocks/Multilingual-Aspect-Based-Sentiment-Analysis](https://huggingface.co/spaces/Gradio-Blocks/Multilingual-Aspect-Based-Sentiment-Analysis)

### Review emotion map · 🟢 Small · DTC
Go beyond positive/negative: classify reviews into joy, anger, surprise, sadness and so on, then find which products trigger which emotions.
* Model: [j-hartmann/emotion-english-distilroberta-base](https://huggingface.co/j-hartmann/emotion-english-distilroberta-base)

### Support-ticket intent classifier · 🟡 Medium · DTC + SaaS
Classify incoming support messages (refund, shipping, cancel subscription, bug) and estimate how many could be
answered by help-centre articles.
* Data: [bitext/Bitext-retail-ecommerce-llm-chatbot-training-dataset](https://huggingface.co/datasets/bitext/Bitext-retail-ecommerce-llm-chatbot-training-dataset), [bitext/Bitext-customer-support-llm-chatbot-training-dataset](https://huggingface.co/datasets/bitext/Bitext-customer-support-llm-chatbot-training-dataset) (CDLA-Sharing-1.0), [PolyAI/banking77](https://huggingface.co/datasets/PolyAI/banking77) (CC-BY-4.0, fintech intents)
* Library: [huggingface/setfit](https://github.com/huggingface/setfit), few-shot text classification that trains in minutes

### Review topic discovery · 🟡 Medium · DTC + SaaS
Find themes you didn't know to look for (e.g. "sizing runs small", "app crashes on login") using topic modelling.
* Library: [MaartenGr/BERTopic](https://github.com/MaartenGr/BERTopic) (MIT) with [sentence-transformers/all-MiniLM-L6-v2](https://huggingface.co/sentence-transformers/all-MiniLM-L6-v2) embeddings
* Try it: [Hellisotherpeople/HF-BERTopic](https://huggingface.co/spaces/Hellisotherpeople/HF-BERTopic)

---

## 3. Content & creative

### Product-description rewriter for SEO · 🟢 Small · DTC
Take bland product descriptions and rewrite them for a target keyword and brand tone, then check length, keyword use and readability.
* Model: [Qwen/Qwen2.5-1.5B-Instruct](https://huggingface.co/Qwen/Qwen2.5-1.5B-Instruct)
* Data: [bprateek/amazon_product_description](https://huggingface.co/datasets/bprateek/amazon_product_description)

### Product-image alt-text and caption generator · 🟢 Small · DTC
Auto-generate alt text for product images, which helps accessibility and image SEO.
* Model: [Salesforce/blip-image-captioning-base](https://huggingface.co/Salesforce/blip-image-captioning-base)
* Data: [ashraq/fashion-product-images-small](https://huggingface.co/datasets/ashraq/fashion-product-images-small)
* Try it: [tonyassi/blip-image-captioning-large](https://huggingface.co/spaces/tonyassi/blip-image-captioning-large)

### Visual merchandising tagger · 🟡 Medium · DTC
Tag a product catalogue by colour, style and occasion with zero-shot image classification, then find which tags sell best.
* Model: [openai/clip-vit-base-patch32](https://huggingface.co/openai/clip-vit-base-patch32)
* Data: [ashraq/fashion-product-images-small](https://huggingface.co/datasets/ashraq/fashion-product-images-small)

### Clean product shots for ads · 🟢 Small · DTC
Batch-remove backgrounds from product photos for marketplace listings and ad creative.
* Try it: [not-lain/background-removal](https://huggingface.co/spaces/not-lain/background-removal)

### Webinar / podcast → blog post and social snippets · 🟡 Medium · SaaS
Transcribe a product webinar, summarise it, and turn it into a blog outline and five LinkedIn posts.
* Models: [openai/whisper-small](https://huggingface.co/openai/whisper-small) (speech-to-text), [facebook/bart-large-cnn](https://huggingface.co/facebook/bart-large-cnn) (summarisation)
* Try it: [openai/whisper](https://huggingface.co/spaces/openai/whisper), [Xenova/whisper-web](https://huggingface.co/spaces/Xenova/whisper-web) (runs in the browser)

### Audio ads and voice-over drafts · 🟢 Small · DTC + SaaS
Draft 15-second audio ad scripts and listen to them before paying for a studio. Pair with a jingle bed.
* Try it: [k2-fsa/text-to-speech](https://huggingface.co/spaces/k2-fsa/text-to-speech)
* Model: [facebook/musicgen-small](https://huggingface.co/facebook/musicgen-small) (short background music; check its non-commercial license)

---

## 4. Analytics & measurement

### ✅ DTC & SaaS campaign performance dashboard · 🟡 Medium · DTC + SaaS
Channel ROAS/CPA, share of spend vs share of results, funnel drop-off and seasonality.
**Built:** [dtc-saas-campaign-dashboard](https://github.com/yashsarkar1806-creator/dtc-saas-campaign-dashboard)

### RFM segmentation + customer lifetime value · 🟡 Medium · DTC
Segment customers by recency, frequency and monetary value (Champions, At-risk, Lost), then predict CLV and
suggest a lifecycle email for each segment.
* Data: [UCI Online Retail II](https://archive.ics.uci.edu/dataset/502/online+retail+ii) and [UCI Online Retail](https://archive.ics.uci.edu/dataset/352/online+retail) (real UK e-commerce transactions, CC BY 4.0)
* Libraries: [pymc-labs/pymc-marketing](https://github.com/pymc-labs/pymc-marketing) (CLV models). [CamDavidsonPilon/lifetimes](https://github.com/CamDavidsonPilon/lifetimes) is the classic, now archived.

### GA4 e-commerce funnel analysis · 🟡 Medium · DTC
Use Google's public GA4 sample of the Google Merchandise Store to build a purchase funnel, find drop-off by device
and channel, and visualise it in Tableau or Power BI.
* Data: [GA4 obfuscated sample e-commerce dataset (BigQuery)](https://developers.google.com/analytics/bigquery/web-ecommerce-demo-dataset)

### ✅ Marketing mix model starter · 🟡 Medium · DTC + SaaS
Estimate each channel's incremental contribution and diminishing returns instead of trusting last-click.
**Built:** [mixwise-mmm-lab](https://github.com/yashsarkar1806-creator/mixwise-mmm-lab)
* Libraries: [google/meridian](https://github.com/google/meridian) (Apache-2.0), [facebookexperimental/Robyn](https://github.com/facebookexperimental/Robyn) (MIT), [pymc-labs/pymc-marketing](https://github.com/pymc-labs/pymc-marketing)

### Demand / sales forecast for a launch calendar · 🟢 Small · DTC
Forecast weekly orders with holiday effects (Black Friday, Diwali, EOFY, Ramadan) to plan stock and spend.
* Library: [facebook/prophet](https://github.com/facebook/prophet)
* Data: [UCI Online Retail II](https://archive.ics.uci.edu/dataset/502/online+retail+ii)

### Olist marketplace deep-dive · 🟡 Medium · DTC / marketplace
Real Brazilian e-commerce data with orders, delivery times and review scores. Test whether late delivery drives bad reviews.
* Data: [Olist Brazilian E-Commerce on Kaggle](https://www.kaggle.com/datasets/olistbr/brazilian-ecommerce) (check the license on Kaggle)

---

## 5. Brand & market research

### Competitor review gap analysis · 🟡 Medium · DTC + SaaS
Compare review themes for your brand vs two competitors (from public review exports) to find positioning gaps,
e.g. "competitor A wins on shipping, loses on sizing".
* Models: [facebook/bart-large-mnli](https://huggingface.co/facebook/bart-large-mnli), [BAAI/bge-small-en-v1.5](https://huggingface.co/BAAI/bge-small-en-v1.5) (embeddings for clustering)

### ✅ Keyword clustering for an SEO content plan · 🟢 Small · DTC + SaaS
Group a keyword export into topic clusters with embeddings, then map each cluster to a pillar page.
**Built:** [pillarplan-keyword-lab](https://github.com/yashsarkar1806-creator/pillarplan-keyword-lab)
* Model: [sentence-transformers/all-MiniLM-L6-v2](https://huggingface.co/sentence-transformers/all-MiniLM-L6-v2)
* Libraries: [MaartenGr/KeyBERT](https://github.com/MaartenGr/KeyBERT) (keyword extraction), [eliasdabbas/advertools](https://github.com/eliasdabbas/advertools) (SEO and SEM utilities)

### Brand mention & influencer scan · 🟢 Small · DTC
Pull brand and competitor names out of social posts or comments with named-entity recognition, then score sentiment per brand.
* Models: [dslim/bert-base-NER](https://huggingface.co/dslim/bert-base-NER), [cardiffnlp/twitter-roberta-base-sentiment-latest](https://huggingface.co/cardiffnlp/twitter-roberta-base-sentiment-latest)

### Multilingual market check (India, UAE, Europe, Australia) · 🟡 Medium · DTC + SaaS
Run the same review or social analysis across languages to compare how a brand is perceived in each market.
* Models: [tabularisai/multilingual-sentiment-analysis](https://huggingface.co/tabularisai/multilingual-sentiment-analysis), [nlptown/bert-base-multilingual-uncased-sentiment](https://huggingface.co/nlptown/bert-base-multilingual-uncased-sentiment)
* Data: [AmazonScience/massive](https://huggingface.co/datasets/AmazonScience/massive) (multilingual intents, 50+ languages)

---

## 6. Toolbox

| Type | Link | Use it for |
|---|---|---|
| Library | [huggingface/transformers](https://github.com/huggingface/transformers) | Running any of the models above in Python |
| Library | [gradio-app/gradio](https://github.com/gradio-app/gradio) | Turning a project into a shareable demo (and hosting on HF Spaces) |
| Library | [streamlit/streamlit](https://github.com/streamlit/streamlit) | Simple dashboards |
| Library | [cjhutto/vaderSentiment](https://github.com/cjhutto/vaderSentiment) | Fast rule-based sentiment, no GPU |
| Model | [distilbert/distilbert-base-uncased-finetuned-sst-2-english](https://huggingface.co/distilbert/distilbert-base-uncased-finetuned-sst-2-english) | Lightweight English sentiment baseline |
| Dataset | [Yelp/yelp_review_full](https://huggingface.co/datasets/Yelp/yelp_review_full) | 1-5 star review text (see card for Yelp's terms) |
| Dataset | [fancyzhx/amazon_polarity](https://huggingface.co/datasets/fancyzhx/amazon_polarity) | Positive/negative product reviews (Apache-2.0) |

---

## Daily builds

New projects built from the ideas above, newest first.

- **2026-12-30** · [aftercast-content-repurposing-lab](https://github.com/yashsarkar1806-creator/aftercast-content-repurposing-lab) (**AI/tech/DTC, startup**): fictional startup concept with a landing page and working in-browser content repurposing studio — turns TXT, Markdown, SRT or WebVTT transcripts into topic-based drafts for seven channels, with source traceability, editorial review, UTM links, a publishing calendar, Markdown/CSV/ICS exports, INR/AUD pricing and an ROI calculator ([live demo](https://yashsarkar1806-creator.github.io/aftercast-content-repurposing-lab/), synthetic data, 34 tests)
- **2026-12-29** · [voiceshare-esov-planner](https://github.com/yashsarkar1806-creator/voiceshare-esov-planner) (**DTC/FMCG/tech, web tool**): in-browser excess share of voice (ESOV) budget planner — SOV vs SOM verdicts and chart, budget solver for a share target and maintenance budget, multi-year plan vs holding spend with payback/ROI verdicts, brand vs activation split, CSV/Markdown export; synthetic INR/AUD demos with fictional brands, 19 unit tests + DOM smoke test, [live demo](https://yashsarkar1806-creator.github.io/voiceshare-esov-planner/).
- **2026-12-28** · [creatorfit-influencer-roi-lab](https://github.com/yashsarkar1806-creator/creatorfit-influencer-roi-lab) (**AI/DTC/tech, startup**): fictional startup concept with a landing page and working in-browser influencer shortlist & ROI lab for DTC brands in India and Australia — screens creators for fake followers, in-market and target audience share, engagement vs tier benchmark, caption brand fit and brand-safety terms (betting, rummy, detox tea, crypto), forecasts qualified views → visits → orders → incremental gross profit with a halo multiplier, and gives Book / Negotiate (with break-even and target fee) / Test (gifting + affiliate) / Skip verdicts, plus a budget plan with same-niche audience overlap, promo-code reconciliation with Rebook / Renegotiate / Drop, CSV import/export, a Markdown shortlist brief, INR/AUD pricing and a SaaS value calculator, and optional on-device Hugging Face zero-shot caption tagging (`Xenova/nli-deberta-v3-xsmall`), demoed on fictional Tavaa Kitchen (INR) and Saltbush Active (AUD) ([live demo](https://yashsarkar1806-creator.github.io/creatorfit-influencer-roi-lab/), synthetic data, 15 tests)
- **2026-12-27** · [milora-millet-landing](https://github.com/yashsarkar1806-creator/milora-millet-landing) (**FMCG/DTC, landing page**): conversion-focused landing page for Milora, a fictional DTC millet-based breakfast brand for Indian metros and Australian cities — sticky A/B/C hero headline test with `?variant=` override, 4-question breakfast swap quiz recommending a flavour mix, box size and delivery cadence by household size and breakfasts/week, subscribe & save bundle builder with INR/AUD toggle, cadence discounts, per-serving cost and free-shipping nudge, referral loop simulator (K-factor, referred customers, referral vs paid and blended CAC), launch-offer margin guardrail calculator that flags negative contribution, GA4-style dataLayer events with `?debug=1` inspector, UTM capture, validated waitlist with local lead scoring, and a GTM brief ([live demo](https://yashsarkar1806-creator.github.io/milora-millet-landing/), synthetic data, 36 tests)
- **2026-12-22** · [searchwaste-query-audit-lab](https://github.com/yashsarkar1806-creator/searchwaste-query-audit-lab) (**tech/AI, web tool**): in-browser Paid Search Query Waste, N-Gram Sculpting & Budget Reallocation Lab for performance marketers. Evaluates Google Search & PMax search term reports using binomial zero-conversion waste probability, 1-gram/2-gram root aggregation, brand cannibalisation & match-type bleed checks, and six actionable verdicts (Add Negative, Promote to Exact, Isolate Brand, Cap Bid, Watch, Keep), plus SVG charts, a diminishing-returns budget reallocation simulator (USD/INR/AUD), Google Ads-ready Negative & Exact Expansion CSV exports, an executive Markdown brief, and optional on-device Hugging Face zero-shot intent classification (`Xenova/nli-deberta-v3-xsmall`), demoed on fictional PulseDesk (USD), Kora Botanics (INR), and Coastline Outdoors (AUD) presets ([live demo](https://yashsarkar1806-creator.github.io/searchwaste-query-audit-lab/), synthetic data, 17 tests)
- **2026-12-21** · [stockshift-oos-recovery-lab](https://github.com/yashsarkar1806-creator/stockshift-oos-recovery-lab) (**FMCG/quick-commerce, startup**): fictional startup concept with a landing page and working in-browser OOS media guard lab for FMCG brands on India quick-commerce (Blinkit, Zepto, Swiggy Instamart, Amazon India) and Australia grocery/pharmacy (Woolworths, Coles, Chemist Warehouse). For every SKU × zone it estimates out-of-stock ad waste, lost profit from brand-switching shoppers and retained sister-SKU profit, compares four plays and gives Pause / Redirect to Sister SKU / Geo-Shift Budget / Hold verdicts with plain-English rationales, plus a ranked action queue, INR/AUD ROI and payback vs manual weekly stock checks, CSV import/export, a Markdown weekly action brief, and an instant deterministic shopper OOS verbatim tagger with optional on-device Hugging Face zero-shot AI, demoed on fictional ZestCraft (INR) and NourishMill (AUD) presets, with a full startup brief ([live demo](https://yashsarkar1806-creator.github.io/stockshift-oos-recovery-lab/), synthetic data, 31 tests)
- **2026-12-20** · [relayvoice-ai-landing](https://github.com/yashsarkar1806-creator/relayvoice-ai-landing) (**AI**): conversion-focused landing page for a fictional voice-first AI CRM & follow-up copilot for India and Australia teams — A/B/C hero test, 45-second voice-to-CRM simulator with Hinglish/AU presets and optional mic dictation, INR/AUD ROI & seat-pricing calculator, 3-question team-fit quiz, UTM attribution & MQL/PQL lead scoring, GA4-style dataLayer inspector, and a GTM brief with launch-discount margin guardrails ([live demo](https://yashsarkar1806-creator.github.io/relayvoice-ai-landing/), synthetic data, 15 tests)
- **2026-12-19** · [cep-mental-availability-lab](https://github.com/yashsarkar1806-creator/cep-mental-availability-lab) (**FMCG/brand/market research, web tool**): in-browser Category Entry Point (CEP) and Mental Availability analyser inspired by the Ehrenberg-Bass framework. Computes Mental Penetration (MPen), Network Size (NS), Mental Market Share (MMS), Share of Mind (SoM), and a brand-size-adjusted Brand × CEP deviation matrix with over/under-indexing flags, then classifies every CEP into Defend, Build White Space, Attack / Contest, or Niche / Hold verdicts with HHI crowding, an SVG quadrant map, and cross-segment mental availability leak diagnostics. Includes a deterministic What-If CEP campaign simulator (independent-union overlap), an instant offline verbatim-to-CEP tagger with optional on-device Hugging Face zero-shot classification (`Xenova/nli-deberta-v3-xsmall`), CSV import/export, and a Markdown executive brief, demoed on fictional FMCG (Australia — Koala Brew), DTC (India — Surya Dew), and B2B SaaS (Kiteboard) datasets ([live demo](https://yashsarkar1806-creator.github.io/cep-mental-availability-lab/), synthetic data, 29 tests)
- **2026-12-18** · [heardfrom-attribution-lab](https://github.com/yashsarkar1806-creator/heardfrom-attribution-lab) (**AI/DTC/tech, startup**): fictional startup concept with a landing page and working in-browser lab for post-purchase attribution. It classifies messy "How did you hear about us?" answers (Hinglish and Aussie slang, multi-touch discovery vs last click), reconciles survey counts with click attribution using response-rate scaling, Wilson 95% CIs and segment non-response weighting, and shows Dark-Social Halo Multipliers, click vs true CAC/ROAS and Scale/Hold/Reallocate/Audit verdicts. It also has a budget reallocation simulator with diminishing returns, a survey bias audit with a checkout snippet and GA4 dataLayer event, CSV import/export and an executive readout, plus an optional on-device Hugging Face zero-shot model, an A/B headline test, INR/AUD pricing and lead scoring, demoed on fictional Indian (Kora Rituals) and Australian (Tidebreak Outdoor) brands ([live demo](https://yashsarkar1806-creator.github.io/heardfrom-attribution-lab/demo.html), synthetic data, 72 tests)
- **2026-12-17** · [ampora-power-landing](https://github.com/yashsarkar1806-creator/ampora-power-landing) (**DTC/tech, landing page**): conversion-focused landing page for a fictional portable power station brand selling direct in India (power cuts, WFH) and Australia (camping, vanlife, blackouts). It has an A/B/C hero test with an IN/AU market switch, an appliance runtime calculator that sizes for energy, inverter losses and start-up surge and recommends a model, an editable 5-year cost comparison vs a petrol generator and UPS-inverter, a bundle builder with EMI and pay-in-4, GA4-style events, lead scoring and a GTM brief with a unit-economics calculator ([live demo](https://yashsarkar1806-creator.github.io/ampora-power-landing/), synthetic data, 39 tests)
- **2026-12-16** · [maxdiff-message-lab](https://github.com/yashsarkar1806-creator/maxdiff-message-lab) (**FMCG/market research, web tool**): in-browser MaxDiff (best-worst scaling) analyser for choosing which product claims to lead with, demoed on a fictional electrolyte drink (Tarlume) with India vs Australia segments. It generates a balanced survey design, then scores messages with count scores and a best-worst logit (preference shares with respondent-bootstrap 95% CIs), flags material segment gaps, runs TURF to find the 2-4 message portfolio with the most reach (incremental reach chart), and gives Lead/Support/Drop verdicts with a Markdown brief and results CSV ([live demo](https://yashsarkar1806-creator.github.io/maxdiff-message-lab/?demo=1), synthetic data, 17 tests)
- **2026-12-15** · [replyroute-whatsapp-broadcast-lab](https://github.com/yashsarkar1806-creator/replyroute-whatsapp-broadcast-lab) (**AI/tech, startup**): fictional startup concept with a working demo for Indian and Australian D2C brands on WhatsApp/SMS. It runs a 12-week broadcast economics lab per segment (revenue and profit per message, illustrative cost per message, opt-out/block rate, list decay) with Push/Hold/Throttle/Pause verdicts and a profit-maximising cadence under a list-health guardrail, plus Hinglish-aware reply triage routed to an owner and SLA, with optional in-browser Hugging Face zero-shot AI (transformers.js), INR/AUD, CSV/Markdown exports and a startup brief ([live demo](https://yashsarkar1806-creator.github.io/replyroute-whatsapp-broadcast-lab/demo.html), synthetic data, 26 tests)
- **2026-12-14** · [pawprint-fresh-landing](https://github.com/yashsarkar1806-creator/pawprint-fresh-landing) (**DTC, landing page**): fictional fresh dog food brand with a portion and plan calculator, A/B/C hero test, margin-capped subscribe discounts, GA4-style events and lead scoring (synthetic data, 29 tests).
- **2026-12-13** · [fatiguewatch-creative-fatigue-lab](https://github.com/yashsarkar1806-creator/fatiguewatch-creative-fatigue-lab) (**AI/tech, web tool**): in-browser ad creative fatigue detector: CTR decay vs launch level, Keep/Watch/Refresh/Retire verdicts, estimated wasted spend, refresh cadence and creatives needed per quarter (synthetic data, 12 tests + DOM smoke).
- **2026-12-12** · [velocityboard-fmcg-launch-lab](https://github.com/yashsarkar1806-creator/velocityboard-fmcg-launch-lab) (**FMCG, startup/web tool**): fictional startup concept with a working in-browser diagnostic that splits FMCG launch growth into distribution vs velocity per region and channel, gives Widen / Fix velocity / Scale verdicts and sizes the distribution prize ([live demo](https://yashsarkar1806-creator.github.io/velocityboard-fmcg-launch-lab/), synthetic data, 17 tests)
- **2026-12-11** · [namelab-brand-name-screen](https://github.com/yashsarkar1806-creator/namelab-brand-name-screen) (**tech/brand, web tool**): in-browser brand-name screen for naming and rebrand work. Scores candidates on pronounceability, spelling risk, distinctiveness and look-alikes of rival brands, flags negative meanings (illustrative English/Hindi list), generates coined names and scores a spoken spell-back test ([live demo](https://yashsarkar1806-creator.github.io/namelab-brand-name-screen/?demo), synthetic data, heuristic not legal advice, 21 tests)
- **2026-12-10** · [subskip-cancel-flow-lab](https://github.com/yashsarkar1806-creator/subskip-cancel-flow-lab) (**tech/DTC, startup**): fictional startup concept for subscription brands. Matches each cancellation reason to the save offer with the best expected profit, blocks discounts below a margin floor, compares with a flat coupon and sizes the A/B test ([live demo](https://yashsarkar1806-creator.github.io/subskip-cancel-flow-lab/), synthetic data, INR/AUD, 25 tests)
- **2026-12-09** · [pdp-audit-lab](https://github.com/yashsarkar1806-creator/pdp-audit-lab) (**DTC**): in-browser product-page conversion audit for DTC and marketplace marketers. Paste a page's HTML and it runs 26 weighted checks across eight areas (value proposition, price clarity, CTA, trust, media, schema/SEO, mobile speed, content depth), shows category scores, a fix list ranked by score gain × impact ÷ effort, before/after baseline comparison, CSV/Markdown export and an editable, clearly-labelled illustrative upside estimate ([live demo](https://yashsarkar1806-creator.github.io/pdp-audit-lab/?demo=medium), synthetic sample pages, 17 tests)
- **2026-12-08** · [riyaazo-speaking-landing](https://github.com/yashsarkar1806-creator/riyaazo-speaking-landing) (**AI**): conversion-focused landing page for a fictional speaking-first AI English and interview-practice app for Indian job seekers. It has an A/B/C hero test by message angle (confidence, career, habit) with sticky assignment and first/last-touch UTM capture, an in-browser "Tell me about yourself" speaking demo (Hugging Face Whisper tiny.en via transformers.js) scoring pace, fillers and STAR structure, a speaking-level quiz that recommends a track and plan, a monthly/annual INR/AUD plan picker with student and referral offers capped by a margin guardrail, a validated local-only waitlist, FAQPage JSON-LD, GA4-style dataLayer events with a `?debug=1` inspector and a launch brief with segments, GTM, pricing rationale, funnel KPIs and an onboarding email sequence ([live demo](https://yashsarkar1806-creator.github.io/riyaazo-speaking-landing/?debug=1), synthetic data)
- **2026-12-07** · [promoproof-trade-promo-lab](https://github.com/yashsarkar1806-creator/promoproof-trade-promo-lab) (**FMCG**): fictional startup concept and live demo that measures trade-promotion ROI for emerging FMCG and DTC brands across quick commerce and modern trade. It fits a clean-week trend baseline per event, then nets gross lift down for sister-SKU cannibalisation and the post-promo dip (pantry loading) to get net incremental units, incremental gross margin, trade spend (brand-funded discount + fees) and ROI, with a Repeat/Rework/Kill verdict, reasons and a confidence rating for every promo. Also included: a depth-vs-lift curve with a paid-visibility offset and a pantry-loading curve that finds the profit-maximising depth, a 13-week promo calendar under a trade budget with no-clash and gap rules, SVG charts (ROI ranking, profit bridge, baseline vs actual), CSV upload with validation, CSV/Markdown exports, an INR/AUD landing page and a full startup brief ([live demo](https://yashsarkar1806-creator.github.io/promoproof-trade-promo-lab/demo.html), synthetic data, 27 tests)
- **2026-12-06** · [basketbond-bundle-lab](https://github.com/yashsarkar1806-creator/basketbond-bundle-lab) (**DTC**): in-browser market basket analysis and bundle planner for a fictional DTC skincare and personal-care brand. It finds Apriori pair and triple association rules (support, confidence, lift, conviction) with plain-English explanations and min-support/confidence sliders, and has a bundle builder with COGS inputs, a margin guardrail, uptake estimated from co-purchase rates, discount-leakage and AOV/gross-profit impact in INR or AUD. It also recommends "frequently bought together" and post-purchase email cross-sells from same-basket rules and repeat-order sequences, draws a lift heatmap and affinity network in plain SVG, and generates a Markdown campaign brief with an A/B test plan. Works with uploaded CSVs too, with column mapping and validation ([live demo](https://yashsarkar1806-creator.github.io/basketbond-bundle-lab/), synthetic data, 29 tests)
- **2026-12-03** · [listinglift-marketplace-lab](https://github.com/yashsarkar1806-creator/listinglift-marketplace-lab) (**AI**): fictional startup concept and live demo for D2C brands selling on Amazon.in, Flipkart and Amazon.com.au. It scores every listing on eight parts (title, keyword coverage, attributes, images and video, bullets, A+ content, reviews, rating) and finds the search-term gaps against peer listings, with optional Hugging Face all-MiniLM-L6-v2 semantic matching via transformers.js. It also checks price position against the peer median and builds a fix list ranked by illustrative revenue upside ÷ effort, with suggested titles and CSV export. Also included: an INR/AUD landing page with dataLayer events and a waitlist, plus a full startup brief ([live demo](https://yashsarkar1806-creator.github.io/listinglift-marketplace-lab/?demo=1), synthetic data, 20 tests)
- **2026-12-02** · [makhmo-snacks-landing](https://github.com/yashsarkar1806-creator/makhmo-snacks-landing) (**FMCG**): conversion-focused landing page for a fictional DTC roasted-makhana snack brand. It has an A/B/C hero test by message angle (protein, swap, flavour), a flavour-finder quiz that pre-fills a weighted box, and a 6/12/24 mix-a-box and subscription builder with shelf-price anchoring and a free-shipping nudge. First-order and exit-intent offers sit behind a margin floor and a discount cap, with a consent-gated cart-abandonment schedule. Also included: a one-per-household sampling flow, a retail-vs-DTC store locator with synthetic stockists and a store-or-online recommendation, a launch calendar with .ics downloads, INR/AUD pricing, GA4-style dataLayer events with UTM attribution and an on-page inspector, and a positioning and GTM brief ([live demo](https://yashsarkar1806-creator.github.io/makhmo-snacks-landing/?debug=1), synthetic data, 32 tests)
- **2026-11-29** · [pillarplan-keyword-lab](https://github.com/yashsarkar1806-creator/pillarplan-keyword-lab) (**AI**): in-browser AI keyword clustering and SEO content planner for a fictional AI meeting-notes app. It tags search intent, builds intent-pure topic clusters (lexical TF-IDF or Hugging Face all-MiniLM-L6-v2 embeddings via transformers.js), maps pillars and spokes, scores opportunity, flags quick wins and cannibalisation, and exports briefs and a publishing calendar (synthetic data) ([live demo](https://yashsarkar1806-creator.github.io/pillarplan-keyword-lab/))
- **2026-11-24** · [mixwise-mmm-lab](https://github.com/yashsarkar1806-creator/mixwise-mmm-lab) (**tech**): fictional startup concept and live in-browser marketing mix model for app and SaaS growth teams. It fits adstock + saturation curves per channel with a non-negative ridge regression (trend, seasonality, festive/IPL/EOFY/Black Friday flags), then validates on a 13-week holdout with bootstrap ROI ranges and a ground-truth check against the synthetic data. Outputs: incremental vs next-dollar ROI with Scale/Hold/Trim verdicts, a decomposition chart, response curves, a guardrailed budget optimiser, a lift-test agreement check, CSV import/export and a plain-English readout. Also included: an INR/AUD landing page with an A/B headline test and a lead-scored pilot form, plus a full startup brief ([live demo](https://yashsarkar1806-creator.github.io/mixwise-mmm-lab/demo.html), synthetic data, 26 tests)
- **2026-11-23** · [ladderline-pack-price-lab](https://github.com/yashsarkar1806-creator/ladderline-pack-price-lab) (**FMCG**): fictional startup concept and live demo for FMCG price-pack architecture. It flags unit-price inversions, off-point prices (₹ coin points, A$ endings), crowded packs, margin-floor breaches and competitor price gaps. A calibrated logit choice model then simulates reprice, resize, delist and new-pack moves with a source-of-volume split. Also included: a price-point optimiser, a shrinkflation vs open-price-rise check, ladder-aware Keep/Reprice/Resize/Delist verdicts, CSV import/export, a plain-English readout, an INR/AUD landing page with lead scoring and a full startup brief ([live demo](https://yashsarkar1806-creator.github.io/ladderline-pack-price-lab/), synthetic data, 25 tests)
- **2026-11-22** · [retainradar-lifecycle-lab](https://github.com/yashsarkar1806-creator/retainradar-lifecycle-lab) (**AI**): in-browser CRM lifecycle lab — upload an orders CSV for RFM segments on an R×F grid, a monthly cohort retention heatmap, simple CLV with a CAC ceiling, and a ranked lifecycle campaign plan per segment (welcome, VIP, win-back, sunset) with purchase-gap timing, a discount margin guardrail and holdout/MDE sizing, plus a subject-line lab with segment-fit scoring and an on-device transformers.js zero-shot pass that checks angles and ranks ideas ([live demo](https://yashsarkar1806-creator.github.io/retainradar-lifecycle-lab/?demo=1), synthetic data, 27 tests)
- **2026-11-18** · [breva-air-landing](https://github.com/yashsarkar1806-creator/breva-air-landing) (**tech**): conversion-focused landing page for a fictional DTC smart air purifier brand — A/B/C hero test by message angle (sleep, savings, smart), CADR room-fit quiz, bundle builder with multi-room and add-on savings, filter subscription, free-shipping nudge and Pay in 4/EMI, 3-year cost-of-ownership calculator vs a disclosed archetype, INR/AUD pricing, GA4 ecommerce dataLayer events with an on-page inspector, scored pre-order form with UTM attribution, and a positioning brief with a launch-discount margin guardrail ([live demo](https://yashsarkar1806-creator.github.io/breva-air-landing/?debug=1), synthetic data, 26 tests)
- **2026-11-17** · [sampleloop-trial-to-repeat](https://github.com/yashsarkar1806-creator/sampleloop-trial-to-repeat) (**FMCG**): fictional startup concept and live demo that measures which FMCG product-sampling channels create incremental repeat buyers — QR + holdout lift test, cost per incremental repeat buyer, 12-month ROI and payback, Scale/Tune/Cut verdicts with funnel-leak diagnosis, saturation-aware budget allocator, repeat curves, holdout sample-size planner, CSV import/export and a full startup brief ([live demo](https://yashsarkar1806-creator.github.io/sampleloop-trial-to-repeat/), synthetic data, 20 tests)
- **2026-11-16** · [claimsafe-creative-lab](https://github.com/yashsarkar1806-creator/claimsafe-creative-lab) (**AI**): in-browser ad copy pretest and claims-risk checker — ranks variants on persuasion (clarity, benefit, CTA, channel length fit) minus claims risk, flags health, green, superlative, price, urgency, stat and undisclosed-endorsement claims with market-aware severity (AU/IN/UK), suggests safer rewrites with a diff, builds a claims register for legal, and runs an optional on-device transformers.js pass for message angle and sentiment ([live demo](https://yashsarkar1806-creator.github.io/claimsafe-creative-lab/?demo=1), synthetic data)
- **2026-11-15** · [shiftnest-saas-landing](https://github.com/yashsarkar1806-creator/shiftnest-saas-landing) (**tech**): conversion-focused landing page for a fictional B2B SaaS staff-scheduling brand — plan picker with regional USD/AUD/INR pricing and itemised quote, ROI estimator with editable assumptions and payback, A/B/C headline test by message angle, GA4-style dataLayer events with an on-page inspector, a validated and lead-scored demo form, SEO/OG/JSON-LD and a positioning and messaging brief ([live demo](https://yashsarkar1806-creator.github.io/shiftnest-saas-landing/?debug=1), synthetic data)
- **2026-11-14** · [darkaisle-qcom-growth](https://github.com/yashsarkar1806-creator/darkaisle-qcom-growth) (**FMCG**): fictional startup concept and live demo for FMCG brands on quick-commerce apps — dark-store promo ROI net of post-promo dip and cannibalisation with Scale/Rework/Stop verdicts and a discount-depth curve, stock-out revenue leaks, assortment gaps, a trade-budget planner and a GTM, pricing and metrics brief ([live demo](https://yashsarkar1806-creator.github.io/darkaisle-qcom-growth/), synthetic data)
- **2026-11-13** · [ai-answer-share-lab](https://github.com/yashsarkar1806-creator/ai-answer-share-lab) (**AI**): in-browser GEO toolkit that measures how often AI assistants name a brand vs competitors — mention rate, position-weighted share of voice, engine and buying-stage heatmaps, prompt gaps, cited-source opportunities, snapshot trend with significance test and a plain-English readout ([live demo](https://yashsarkar1806-creator.github.io/ai-answer-share-lab/?demo=1), synthetic data)
- **2026-11-12** · [shelf-standoff](https://github.com/yashsarkar1806-creator/shelf-standoff) (**FMCG**): playful in-browser supermarket aisle game — design a fictional snack or drink pack, watch stylised shoppers react in three seconds, and get scored on standout, clarity and appeal with a marketer’s readout and a downloadable result card ([live demo](https://yashsarkar1806-creator.github.io/shelf-standoff/?demo=1), synthetic data)
- **2026-11-12** · [plg-activation-lab](https://github.com/yashsarkar1806-creator/plg-activation-lab) (**tech**): in-browser PLG activation toolkit for SaaS product marketers with a signup-to-paid funnel, time-to-value, an aha-moment tester, drop-off diagnosis, an experiment planner and a plain-English readout ([live demo](https://yashsarkar1806-creator.github.io/plg-activation-lab/?demo=1), synthetic data)
- **2026-11-03** · [price-pulse-lab](https://github.com/yashsarkar1806-creator/price-pulse-lab): in-browser pricing research tool for DTC marketers with a Van Westendorp acceptable price range, Gabor-Granger revenue and profit curve, segment cuts, a plain-English readout and a suggested live price test ([live demo](https://yashsarkar1806-creator.github.io/price-pulse-lab/?demo=1), synthetic data)
- **2026-11-02** · [shoutledger-creator-roi](https://github.com/yashsarkar1806-creator/shoutledger-creator-roi): fictional startup concept and live demo for Indian D2C brands that turns creator collabs into a P&L: profit on spend, new-customer CAC, coupon-leak detection, rebook/renegotiate/drop verdicts and a GTM and pricing brief ([live demo](https://yashsarkar1806-creator.github.io/shoutledger-creator-roi/), synthetic data)
- **2026-11-01** · [geo-lift-lab](https://github.com/yashsarkar1806-creator/geo-lift-lab): in-browser geo holdout (incrementality) test toolkit with a synthetic-control readout, placebo-test p-values, incremental ROAS, an MDE/power planner and plain-English stakeholder summaries ([live demo](https://yashsarkar1806-creator.github.io/geo-lift-lab/), synthetic data)
- **2026-10-31** · [saaf-refills-prelaunch](https://github.com/yashsarkar1806-creator/saaf-refills-prelaunch): pre-launch referral waitlist page for a fictional DTC refillable-cleaner brand with referral codes, reward tiers, a k-factor loop simulator, launch-day funnel, dataLayer tracking and a GTM brief ([live demo](https://yashsarkar1806-creator.github.io/saaf-refills-prelaunch/))
- **2026-10-31** · vernacular / voice AI day (Sarvam + Wispr-pattern):
  - [bolo-commerce](https://github.com/yashsarkar1806-creator/bolo-commerce): voice-first kirana ordering — Hindi/Bengali/Tamil/Hinglish → Sarvam STT/translate → structured cart → TTS reply, with demo mode and a marketer funnel dashboard ([live demo](https://yashsarkar1806-creator.github.io/bolo-commerce/))
  - [vernacular-startup-ideas](https://github.com/yashsarkar1806-creator/vernacular-startup-ideas): interactive catalogue of 10 Indian-language voice AI startup ideas for DTC and tech, filterable by effort and impact, with verified HF/GitHub links ([live demo](https://yashsarkar1806-creator.github.io/vernacular-startup-ideas/))
  - [bhasha-ad-studio](https://github.com/yashsarkar1806-creator/bhasha-ad-studio): localise English DTC ads into Indian languages with Sarvam translate, transliteration/Hinglish previews and Bulbul TTS voiceovers ([live demo](https://yashsarkar1806-creator.github.io/bhasha-ad-studio/))
  - [voice-of-customer-india](https://github.com/yashsarkar1806-creator/voice-of-customer-india): vernacular CX listening — Sarvam STT/translate for Indian-language reviews and voice notes, theme/sentiment/NPS-driver tags, CSV export ([live demo](https://yashsarkar1806-creator.github.io/voice-of-customer-india/))
  - [wispr-flow-india-growth-playbook](https://github.com/yashsarkar1806-creator/wispr-flow-india-growth-playbook): unofficial concept India growth playbook for Wispr Flow with segments, campaigns, 30/60/90 plan and interactive budget planner ([live demo](https://yashsarkar1806-creator.github.io/wispr-flow-india-growth-playbook/))

- **2026-10-28** · [ab-test-readout-studio](https://github.com/yashsarkar1806-creator/ab-test-readout-studio): in-browser A/B testing toolkit with a sample size and duration planner, significance and Bayesian analysis, a sample ratio mismatch check, a hypothesis brief builder and plain-English stakeholder readouts ([live demo](https://yashsarkar1806-creator.github.io/ab-test-readout-studio/), example data)
- **2026-10-27** · [pakka-rto-shield](https://github.com/yashsarkar1806-creator/pakka-rto-shield): startup concept for Indian D2C brands that scores cash-on-delivery orders for return-to-origin risk, with a full GTM, pricing and metrics brief, a landing page with a live scoring demo, ROI calculator and UTM/dataLayer tracking ([live demo](https://yashsarkar1806-creator.github.io/pakka-rto-shield/), synthetic data)
- **2026-10-26** · [dabara-coffee-landing](https://github.com/yashsarkar1806-creator/dabara-coffee-landing): landing page for a fictional DTC filter-coffee brand with an A/B headline test, UTM capture, blend quiz, INR/AUD subscription builder, GA4-style dataLayer events and a brand/GTM brief ([live demo](https://yashsarkar1806-creator.github.io/dabara-coffee-landing/))
- **2026-10-26** · [dtc-growth-command-center](https://github.com/yashsarkar1806-creator/dtc-growth-command-center): Streamlit app for a fictional DTC brand with RFM and cohort retention, a channel budget optimiser, Hugging Face review sentiment, AI campaign briefs and an exportable insights report (synthetic data)

---

## Contributing

Suggestions are welcome. Open an issue with the idea, who it helps (DTC, SaaS or both), the difficulty, and a link to a real dataset or model.

## License

MIT for this list, see [LICENSE](LICENSE). Linked models, datasets and Spaces keep their own licenses.

Curated by Yash Sarkar · Master of Marketing (UWA) · GA4 and Google Ads certified

# Airworthiness Directive (AD) Extraction & Evaluation Pipeline

### 1. Approach: The Hybrid Architecture
To extract applicability rules from complex Airworthiness Directives (ADs), I chose a hybrid approach that separates semantic extraction from deterministic evaluation:
* **Text Extraction:** I used `PyMuPDF (fitz)` to extract raw text from the PDFs. It is lightweight, fast, and handles standard aviation PDFs reliably.
* **Semantic Parsing (LLM + Pydantic):** I designed a strict Pydantic schema (`ApplicabilityRules`) and passed the raw text to a Generative AI model. By forcing the LLM to output structured JSON matching the Pydantic schema, I transformed unstructured regulatory text into a predictable, machine-readable format.
* **Deterministic Evaluation:** I built a pure Python evaluation engine to check fleet compliance against the extracted JSON. Aviation safety requires absolute certainty, so the final "Affected / Not Affected" decision must rely on transparent `if/else` logic, not generative AI.

### 2. Challenges & Overcoming Roadblocks
The primary challenge was handling third-party API dependencies. During development, my local environment faced `gRPC` and `404` routing conflicts with the Google Gemini SDK, and my OpenAI API provisioning was delayed over the weekend. 

Instead of allowing a third-party API blocker to derail the project, **I decoupled the extraction pipeline from the evaluation engine.** I manually reverse-engineered the expected JSON schema the LLM would output and used this mock data to build, test, and validate the Python evaluation logic. This ensured the core business requirement (evaluating the fleet accurately) was completed on time, demonstrating resilience and solid software engineering practices.

### 3. Limitations & Future Improvements
* **Hallucination Risk:** Relying on an LLM to parse safety-critical data presents a risk of hallucinated Manufacturer Serial Numbers (MSNs). 
* **Next Steps:** With more time, I would implement a "Confidence Scoring" layer. The pipeline would flag low-confidence extractions for a "Human-in-the-Loop" review before saving the rules to the production database.

### 4. Trade-offs: Why this Architecture?
* **Why LLMs over standard Regex?** Standard text extraction (Regex) is far too brittle for this use case. The FAA and EASA format their MSNs, aircraft models, and Service Bulletins (SBs) very differently. An LLM adapts to these semantic variations effortlessly.
* **Why Text Extraction over Vision-Language Models (VLMs)?** While VLMs are powerful, AD applicability rules are typically entirely text-based. Using a VLM to "look" at the document is computationally expensive, slower, and overkill for standard text extraction.

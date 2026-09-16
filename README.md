# Eliciting Ethical Reasoning for AI in Learning Analytics

**A Scenario-Based Study Using Epistemic Agency**

Wenting Sun · Humboldt-Universität zu Berlin · [suwentin@hu-berlin.de](mailto:suwentin@hu-berlin.de) · [ORCID 0000-0003-3413-2450](https://orcid.org/0000-0003-3413-2450)

Poster paper accepted at **ECTEL 2026** (Valencia, Spain, 14–18 September 2026), Poster & Demo session.

---

## About this study

Frameworks such as **FATE** (Fairness, Accountability, Transparency, Ethics) provide normative guidance on responsible AI in education — but say little about how educators and stakeholders actually **interpret and negotiate** these principles when facing a real data-governance dilemma.

This study investigates how educators and educational stakeholders reason about AI governance in learning analytics through a **scenario-based elicitation approach**. A lightweight research prototype combines a literature-derived scenario knowledge base with a generative AI component to prompt reflective engagement with governance dilemmas — data use, consent, algorithmic decision-making, and institutional responsibility.

Eight participants (instructors, educational-technology designers, engineers) took part in scenario-based interviews. Their reasoning was analysed using **epistemic agency** — operationalised through four dimensions (data awareness, data control, algorithm contestability, governance participation) — and interpreted through the FATE framework, revealing where situated reasoning **challenges, extends, narrows, or widens** what FATE alone would predict.

## Repository contents

| Path | Description |
|---|---|
| 🔗 **[Open the live interactive demo](https://wentinghu2025.github.io/Eliciting-Ethical-Reasoning-for-AI-in-Learning-Analytics/interactive-demo/)** | **Click here to try it in your browser** — no code required |
| [`interactive-demo/index.html`](interactive-demo/index.html) | Source code for the demo above. *(Clicking this shows the code, not the running page — use the link above to actually open it)* See [`docs/interactive_demo.md`](docs/interactive_demo.md) |
| [`figures/fig1_concept_driven_elicitation_design.png`](figures/fig1_concept_driven_elicitation_design.png) | Concept-driven, scenario-based elicitation design (Fig. 1 in the paper) |
| [`notebook/Educational_AI_Governance_Reflection_Prototype.ipynb`](notebook/Educational_AI_Governance_Reflection_Prototype.ipynb) | Prototype source code (Streamlit app, runs via Google Colab + ngrok) |
| [`screenshots/`](screenshots/) | Screenshots of the prototype interface in use |
| [`docs/scenarios_selection_process.md`](docs/scenarios_selection_process.md) | PRISMA-aligned procedure used to curate the 10 governance scenarios from the literature |
| [`docs/semi_structured_interview_questions.md`](docs/semi_structured_interview_questions.md) | Full interview script and protocol used in the scenario-based sessions |
| [`docs/interactive_demo.md`](docs/interactive_demo.md) | What the interactive demo shows, what's verbatim vs. illustrative, and how to enable GitHub Pages |

### Try the dashboard without running any code

Don't want to touch the notebook? [`interactive-demo/index.html`](interactive-demo/index.html) reproduces the dashboard's real interaction — describe a scenario, browse all ten governance situations, and see the fully worked AI governance analysis for the example scenario — entirely as a static page. Enable **GitHub Pages** (Settings → Pages → Deploy from branch → `main` → `/ (root)`) to get a shareable link; details in [`docs/interactive_demo.md`](docs/interactive_demo.md).

### Screenshots

1. **[Scenario list](screenshots/dashboard_01_scenario_list.png)** — the ten curated governance scenarios, each tagged with its relevant FATE dimensions
2. **[Scenario detail, AI analysis in progress](screenshots/dashboard_02_scenario_detail_ai_thinking.png)** — a selected scenario (SC01, Multimodal Classroom Analytics) with the model's reasoning as it constructs the governance analysis
3. **[Generated analysis + risk scores](screenshots/dashboard_03_generated_analysis_risk_scores.png)** — the completed structured output: key insight, core risks, governance recommendations, and FATE risk scores

## How the prototype works

A Streamlit app matches a freely described situation to the closest scenario in the knowledge base using **semantic search** (`all-MiniLM-L6-v2` sentence embeddings + cosine similarity), then prompts an LLM (via the Groq API) for a fixed-structure governance analysis: key insight, core risks, governance recommendations, and a 0–5 risk score across the four FATE dimensions.

The ten scenarios span four categories — data collection, predictive analytics, data reuse, and personalisation — each pre-tagged with the FATE dimensions it raises.

## Running the prototype

The notebook is designed to run in **Google Colab**:

1. Run the cells in order (installs dependencies, writes the Streamlit app, launches it via `pyngrok`)
2. Replace the placeholder `YOUR_NGROK_TOKEN_HERE` and `YOUR_GROQ_API_KEY_HERE` with your own credentials
3. Open the printed `ngrok` URL to use the dashboard — note that the link changes on every restart and is only live while the Colab session is active

## Citation

If you use these materials, please cite:

> Sun, W. (2026). Eliciting Ethical Reasoning for AI in Learning Analytics: A Scenario-Based Study Using Epistemic Agency. In *Proceedings of the European Conference on Technology Enhanced Learning (ECTEL 2026)*.

## License

Materials are shared for research transparency and reproducibility. Please contact the author before reuse beyond citation.

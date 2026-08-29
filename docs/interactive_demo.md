# Interactive demo

[`interactive-demo/index.html`](../interactive-demo/index.html) is a **static, self-contained web page** that lets anyone explore the governance reflection prototype's real interaction directly in a browser — no Python, no Colab, no API key required.

**Live version (once GitHub Pages is enabled — see below):**
`https://wentinghu2025.github.io/Eliciting-Ethical-Reasoning-for-AI-in-Learning-Analytics/interactive-demo/`

## What it shows

The demo reproduces the actual layout of the Streamlit app — a single continuous page, all ten scenarios listed as cards, each with its own **"Generate AI Governance Analysis"** button, plus the free-text scenario matcher at the top:

1. **The scenario search box** — describe a situation in your own words and the demo highlights the closest-matching scenario among the ten.
2. **All ten scenarios, grouped by category** (Data Collection, Predictive Analytics, Data Reuse, Personalisation) — each with its real description and FATE tags, exactly as tagged in `scenario_kb` in the notebook.
3. **The fully worked example (SC01, Multimodal Classroom Analytics)** — clicking "Generate AI Governance Analysis" reveals the model's actual captured output: key insight, core risks, governance recommendations, an expandable detailed analysis, and the four FATE risk scores as bars.

## What's real and what's illustrative

| Element | Status |
|---|---|
| All ten scenario titles, descriptions, categories, FATE tags | Verbatim from `scenario_kb` in the notebook |
| SC01's generated analysis (key insight, core risks, recommendations, detailed analysis, risk scores) | Verbatim from the prototype's actual captured output |
| SC02–SC10 generated analyses | Not included — these are generated live by the LLM in the real prototype. Clicking their button shows a note linking back to the notebook |
| The scenario matcher | Functional, but uses simple keyword overlap rather than the real prototype's sentence-transformer embeddings + cosine similarity. This is stated directly under the search box |

## Why a static demo, alongside the notebook

The notebook (`notebook/Educational_AI_Governance_Reflection_Prototype.ipynb`) is the actual prototype — it needs a Groq API key and an `ngrok` tunnel to run, and depends on `sentence-transformers` for the semantic matching. That's the right tool for reproducing the study, but it's a real barrier for a poster reader who just wants to see *what the interaction feels like*. The static demo removes that barrier for browsing and comparison, while being explicit about the two things it cannot fully replicate without the actual model call: live-generated analyses for scenarios beyond SC01, and true semantic (rather than keyword) matching.

## Enabling GitHub Pages (so the demo has a public URL)

1. In the repository, go to **Settings → Pages**
2. Under **Build and deployment → Source**, choose **Deploy from a branch**
3. Under **Branch**, choose **main** and folder **/ (root)** — then **Save**
4. Wait a minute or two, then the demo will be live at:
   `https://wentinghu2025.github.io/Eliciting-Ethical-Reasoning-for-AI-in-Learning-Analytics/interactive-demo/`

Once that URL is live, it's a good candidate for the poster's QR code — it opens directly into the interactive demo instead of the repository's file listing.

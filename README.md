# RecruitIQ

**A configurable candidate-to-job matching and ranking dashboard.**

RecruitIQ is a Python and Streamlit application that compares structured candidate profiles with a job description. It combines rule-based scoring across six dimensions with Sentence Transformers semantic similarity, then presents ranked results and component-level explanations.

> **Decision-support prototype:** RecruitIQ is not a validated hiring assessment, does not predict job performance, and must not be used as an autonomous hiring or rejection system. Its scores depend on the supplied data, hand-authored rules, and configurable weights. Human review and independent fairness validation are required before any real-world use.

## What it does

1. Accepts a job description as a text file (or uses the built-in sample job description).
2. Loads candidate profiles from JSON (or uses the bundled sample dataset).
3. Builds structured candidate and job representations.
4. Scores each candidate across six dimensions.
5. Combines the dimension scores using configurable weights and additional scoring adjustments.
6. Ranks candidates and displays the score breakdown, explanations, charts, and CSV/JSON exports.

## Features

- **Hybrid matching:** combines structured rule-based signals with semantic similarity.
- **Six scoring dimensions:** experience, skills, career, behaviour, recruiter constraints, and semantic similarity.
- **Configurable weights:** adjust the contribution of each dimension for a ranking run.
- **Candidate-level explanations:** exposes each dimension's score, weight, weighted contribution, reason, and evidence payload.
- **Interactive dashboard:** candidate leaderboard, top-candidate spotlight, detail view, score distribution, and processing timeline.
- **Export:** writes ranked results to CSV and JSON.
- **Embedding cache:** reuses candidate embeddings by candidate-document content hash within the running process.

## Screenshots

### Dashboard

![RecruitIQ dashboard](assets/dashboard1.png)

![Candidate ranking dashboard](assets/dashboard2.png)

![Candidate detail view](assets/dashboard3.png)

![Candidate analytics](assets/dashboard4.png)

![Recruiter workflow](assets/dashboard5.png)

## Architecture

![RecruitIQ architecture](assets/architecture.png)

The main execution path is:

```text
Job description (.txt) ──> JobFactory ─────────────┐
                                                   │
Candidate profiles (.json) -> CandidateFactory     │
             │                                     │
             v                                     v
      CandidateAnalyzer                       Job model
             │                                     │
             └──────────────┬──────────────────────┘
                            v
                       HybridMatcher
             ┌──────────────┼────────────────────────────┐
             v              v             v              v
        Experience       Skills        Career       Behaviour
        Matcher          Matcher       Matcher      Matcher
             + Recruiter Matcher + Semantic Matcher
                            │
                            v
                 Weighted score + adjustments
                            │
                            v
                     RankingEngine
                            │
             ┌──────────────┴──────────────┐
             v                             v
      Streamlit dashboard             CSV / JSON
```

Relevant implementation modules:

| Module | Responsibility |
|---|---|
| `app.py` | Streamlit entry point and pipeline orchestration |
| `src/factories/` | Creates job and candidate domain objects |
| `src/analyzers/candidate_analyzer.py` | Derives candidate-level features |
| `src/matching/matcher.py` | Runs the six matchers and aggregates scores |
| `src/matching/semantic_matcher.py` | Sentence Transformers embeddings and cosine similarity |
| `src/config/scoring.py` | Default weights and matcher-specific scoring configuration |
| `src/core/ranking_engine.py` | Sorts results and assigns ranks and relative percentiles |
| `src/core/output_writer.py` | Writes CSV and JSON output |
| `src/ui/` | Sidebar, metrics, charts, leaderboard, and candidate detail views |

## Scoring model

Each matcher returns a score on a 0–100 scale. The default top-level weights are:

| Dimension | Default weight |
|---|---:|
| Experience | 0.18 |
| Skills | 0.20 |
| Career | 0.15 |
| Behaviour | 0.10 |
| Recruiter constraints | 0.07 |
| Semantic similarity | 0.30 |
| **Total** | **1.00** |

The weighted base score is:

```text
base_score = Σ(dimension_score × dimension_weight)
```

The current implementation then applies additional rule-based adjustments:

- A consistency bonus for each dimension score at or above 80.
- A critical-skill/semantic penalty when the relevant score is below 45.
- A career-score penalty when the career score is below 40.
- An experience bonus when experience and semantic scores both meet configured thresholds.
- A balance bonus when the spread between the highest and lowest dimension scores is small.

The result is clamped to the 0–100 range. The exact rules are implemented in `src/matching/matcher.py`; default weights and thresholds are in `src/config/scoring.py`.

**Important:** the overall score is a heuristic ranking score, not a probability, calibrated assessment, or measure of a person's value. The UI allows weights to be changed; users should ensure the weights sum to 1.0. The current interface warns when they do not, but does not automatically normalize them.

### Semantic similarity

RecruitIQ uses the `all-MiniLM-L6-v2` Sentence Transformers model. It builds text representations of the candidate and job, encodes them, computes cosine similarity, and maps that similarity to a calibrated score. Candidate embeddings are cached by a SHA-256 hash of the candidate document content.

Semantic similarity measures text-level alignment. It does not establish that a candidate possesses a skill or can perform a job.

## Running locally

### Requirements

- Python 3.10 or newer
- pip
- Internet access on first run to install dependencies and download the Sentence Transformers model (unless already cached)

### Installation

**Windows PowerShell**

```powershell
git clone https://github.com/GitROG09/RecruitIQ.git
cd RecruitIQ

python -m venv .venv
.\.venv\Scripts\Activate.ps1

python -m pip install --upgrade pip
pip install -r requirements.txt
```

**macOS / Linux**

```bash
git clone https://github.com/GitROG09/RecruitIQ.git
cd RecruitIQ

python3 -m venv .venv
source .venv/bin/activate

python -m pip install --upgrade pip
pip install -r requirements.txt
```

### Launch

```bash
streamlit run app.py
```

Open the local URL printed by Streamlit.

## Using the dashboard

1. Upload a job description in `.txt` format, or leave it empty to use the sample job description.
2. Upload candidate profiles in `.json` format, or leave them empty to use `data/raw/sample_candidates.json`.
3. Optionally adjust the six scoring weights in the sidebar. Keep their sum at 1.0 for the intended weighted-score interpretation.
4. Select **Analyze Candidates**.
5. Review the ranked list and open individual candidate details to inspect dimension scores and explanations.
6. Export the results as CSV or JSON.

The bundled sample candidate file is provided to demonstrate the expected input format. Inspect it before preparing your own JSON file.

## Output

The ranking pipeline produces:

- Candidate rank and relative percentile within the submitted candidate set.
- Overall heuristic score.
- Individual dimension scores.
- Structured reasoning and evidence fields.
- CSV and JSON exports.

A percentile is relative to the candidates in the current run; it is not a population percentile or a hiring-success probability.

## Technology

| Area | Tools |
|---|---|
| Language | Python |
| Application | Streamlit |
| Semantic embeddings | Sentence Transformers, `all-MiniLM-L6-v2` |
| Numerical processing | NumPy |
| Data handling | Pandas |
| Visualizations | Plotly |
| Model dependencies | PyTorch, Transformers |

## Repository structure

```text
RecruitIQ/
├── app.py
├── requirements.txt
├── runtime.txt
├── assets/
│   ├── architecture.png
│   ├── dashboard1.png
│   ├── dashboard2.png
│   ├── dashboard3.png
│   ├── dashboard4.png
│   ├── dashboard5.png
│   └── workflow.png
├── data/
│   ├── raw/
│   │   └── sample_candidates.json
│   └── output/
└── src/
    ├── analyzers/
    ├── config/
    ├── core/
    ├── factories/
    ├── jd_engine/
    ├── knowledge/
    ├── knowledge_engine/
    ├── matching/
    ├── models/
    ├── ui/
    └── utils/
```

## Limitations and responsible use

RecruitIQ is an experimental matching prototype. Before considering use in a real hiring workflow, the following issues need to be addressed:

- **No demonstrated predictive validity:** no independent evidence currently establishes that the score predicts job performance or improves hiring outcomes.
- **No fairness audit:** the scoring rules and input features have not been validated for disparate impact across demographic groups.
- **Proxy risk:** career-tenure, activity, GitHub, relocation, salary, and other signals can disadvantage candidates for reasons unrelated to job capability. Some may reflect access, opportunity, disability, caregiving, geography, or personal circumstances.
- **Data quality:** missing, outdated, self-reported, or inconsistent candidate information can materially change scores.
- **Weight sensitivity:** different weights and heuristic adjustments can change the ordering. The current weights are design choices, not empirically learned parameters.
- **Semantic limitations:** embedding similarity can reward wording overlap and miss relevant experience expressed differently.
- **Privacy:** candidate data is sensitive. Use synthetic or properly authorized data, minimize retention, restrict access, and do not upload personal data without an appropriate lawful basis and consent where required.
- **Human oversight:** recruiters must inspect source evidence, assess job-related criteria, and make decisions independently. Do not automatically reject or select candidates based on RecruitIQ scores.

The project should be treated as a demonstration of configurable matching, explainability-oriented UI, and ranking-pipeline engineering—not as a production-ready or bias-free hiring system.

## Team

Developed by **Team TechTwins** for the **Redrob AI Hiring Challenge**.

- Gitesh Patil — Team Leader
- Vaibhavi Khilare — Team Member

## License

No license file was confirmed during this repository review. Unless a license is added, GitHub's default copyright rules apply; reuse and redistribution are not automatically permitted.

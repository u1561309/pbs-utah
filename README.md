# PBS Utah donor prediction

## Business problem statement

The [project brief](Business%20Problem%20Statement%20%28PBS%20Utah%29.docx) describes an annual funding gap of about $2 million and limited staff time to research potential major donors. PBS Utah has donor information across Team Approach, UNITE and VPPA, but needs a better way to use it to prioritize fundraising outreach.

Our goal is to build a reusable data preparation and modeling pipeline that helps the Major Gifts team identify promising donors and use its time more effectively. Planned outputs include donor scores and a dashboard to support staff decisions; the project will not automatically contact donors or make final fundraising decisions. The current giving-increase prediction task is a starting point, not a confirmed definition of major-donor potential, and results on synthetic data need validation on real data.

## Table of contents

- [Business problem statement](#business-problem-statement)
- [Project overview](#project-overview)
- [Our solution](#our-solution)
- [My contribution](#my-contribution)
- [Business value](#business-value)
- [Difficulties we encountered](#difficulties-we-encountered)
- [What I learned](#what-i-learned)
- [Current status and remaining work](#current-status-and-remaining-work)
- [Environment](#environment)
- [Inputs and reproduction](#inputs-and-reproduction)
- [Analysis scope](#analysis-scope)
- [Collaboration](#collaboration)

## Project overview

Goal: understand the supplied donor data, prepare validated analytical tables, and document insights useful for later model building. The source data contains synthetic placeholders. Descriptive associations are hypotheses, not estimates of outreach impact or cost savings.

## Our solution

We developed a Python workflow to check donor records, prepare historical giving features, and compare models that rank donors by their likelihood of increasing their giving. The working outcome is an increase of at least 25% and 25 recorded units over the following 12 months. This is a practical starting point for donor prioritization, rather than an agreed definition of a major donor.

The workflow includes:

1. Checking links, amounts, dates and duplicates, with an audit trail for excluded or unresolved records. Synthetic ID labels are not used as cleaning shortcuts or predictors.
2. Exploring giving trends, repeat giving, fundraising categories and data quality.
3. Calculating features from information available before each prediction date, including giving amounts, payment frequency, recency and observed donor history.
4. Comparing logistic regression, a shallow decision tree, random forest and histogram gradient boosting with five simple ranking rules across three chronological validation periods.
5. Saving models, historical validation scores, comparison tables and explanations so the analysis can be repeated.

In the refined comparison, gradient boosting had the highest mean average precision, our primary ranking measure. It identified about 95 donors who later increased their giving among the top 500 on average, compared with 84 for random forest, 68 for logistic regression and 62 for the strongest simple rule. These averages account for tied scores and variation across validation periods; they are synthetic-data results, not expected returns from an outreach campaign.

The main asset is the reusable pipeline. A dashboard and a current donor priority list are planned outputs, not completed deliverables demonstrated here.

## My contribution

I am Asmita Bhandari. My work focused on data preparation, exploratory analysis and the donor-model comparison. With AI assistance, I worked on the Python cleaning checks, historical features, model comparisons, validation checks and explanations of the results. I also organized the notebooks, prepared HTML exports and documented the project in GitHub.

I used AI to help write and run Python commands, explore the outputs and improve the explanations. The refined notebook includes an AI-use disclosure. Dashboard development is a separate planned group deliverable.

## Business value

The solution could help the Major Gifts team narrow a large donor pool into a smaller list for review, reducing time spent searching for promising donors. A reusable workflow would also make it easier to update the analysis when new records become available and to explain how the rankings were produced.

The potential value is better-informed prioritization, not a demonstrated reduction in costs or an increase in donations. Predicting a giving increase does not prove that contacting someone will cause it. Actual staff savings, additional revenue and progress toward the funding gap would need to be measured with real data and outreach outcomes.

## Difficulties we encountered

- **Copied records and misleading labels:** the instructor's updated data dictionary explained that some records were artificial copies. We built matching checks using business fields rather than special ID prefixes. Earlier results remain historical and should not be mistaken for the refined results.
- **Different record meanings:** payments, soft credits and legacy constituent links cannot simply be combined. Soft credits are recognition, not extra cash, and some legacy payments have more than one constituent link.
- **Limited examples of large gifts:** high donation thresholds produced very few positive outcomes. We used a giving-increase target for the initial comparison while keeping the major-gift definition open.
- **Risk of using future information:** current donor labels and later donations could make historical predictions look better than they really are. Features use past records, and training outcomes must be known before the validation date.
- **Unclear dates and categories:** viewing-year labels, broad fundraising categories and unusually low June payment counts limit interpretation. Missing viewing records are not assumed to mean no viewing.
- **Evaluation limits:** the earlier final test had already been used. The refined comparison therefore uses chronological validation periods and does not claim a new independent final-test result.
- **Missing operational information:** costs, staff effort and current outreach outcomes were not supplied, so we could not establish fundraising return or staff efficiency.

## What I learned

I learned that checking what each row represents is just as important as choosing a model. A copied payment or an incorrect join can change the results even when the code runs without errors. Cleaning rules also need to work beyond the synthetic dataset.

I learned to compare models against simple rules, use time-based validation and keep future information out of predictors. Average precision and results among the highest-ranked donors were more useful for this task than accuracy alone, because giving increases are relatively uncommon. I also learned that a stronger prediction is not proof of an outreach effect, and that clear explanations, reproducible code and honest limitations are part of the final deliverable.

## Current status and remaining work

Data exploration, the notice-aware financial cleaning and the refined four-model comparison are complete as local experiments. The refined comparison passed 10 cleaning behavior tests and 34 comparison checks. Gradient boosting is the leading candidate for further evaluation; logistic regression remains a simpler benchmark.

Before operational use, we still need to confirm the business outcome, review model errors and stability, validate on a new untouched period or real data, and establish how new donor scores will be generated and reviewed. A production dashboard, a current outreach list, calibrated probabilities and measured business benefits are not yet complete. The refined scripts, report and source notebook also need to be included in the GitHub submission; updating this README alone does not publish them.

## Environment

Run commands from this folder. The recorded analysis environment is Python 3.14.7; exact package versions are in `analysis/requirements-modeling.txt`.

```sh
python3 -m venv .venv
source .venv/bin/activate
python -m pip install -r requirements.txt
```

For interactive notebook editing, install JupyterLab in your own environment. Executed working notebooks are in the root; matching source-only collaboration copies are in `notebooks/`:

| Notebook | Purpose |
| --- | --- |
| `analysis.ipynb` | Plain-language stakeholder report with compact tables, giving trends and refreshed outputs |
| `data_preparation.ipynb` | Source checks, cleanup and reconciliation |
| `modeling.ipynb` | Historical outcome feasibility, model comparison and consumed final test |
| `refined_comparison.ipynb` | Updated copy checks, four-model comparison, validation results and AI-use disclosure |

The reproduction command uses `notebooks/data_preparation.ipynb` when the root preparation notebook is absent. For interactive work on a fresh checkout, copy the shared notebooks to the root without overwriting existing working notebooks. A full pre-cleanup backup is retained locally at `data/notebook_archive/analysis_before_cleanup_20261011.ipynb`. The refined comparison source notebook is `notebooks/refined_comparison.ipynb`; the older modeling notebook is retained as an earlier experiment.

## Inputs and reproduction

Obtain the eight original exports separately and place them in the project root: `campaign_codes.csv`, `constituents_w_memberships.csv`, `cultivation.csv`, `officer_portfolios.csv`, `passport_viewing.txt`, `soft_credits.csv`, `team_approach_legacy_payments.txt`, `unite_payments.txt`. Raw exports and all generated `data/` files are excluded from Git. Current operational data, permissions and staffing estimates are not required for this EDA.

Rebuild cleaning and both descriptive EDA phases:

```sh
MPLBACKEND=Agg python -m analysis.reproduce_eda
```

Or reuse a validated cleaning run:

```sh
MPLBACKEND=Agg python -m analysis.reproduce_eda --cleaned-run data/cleaned/<run_id>
```

The command executes the identified cleanup cells from `data_preparation.ipynb` and invokes reusable EDA modules. Each run writes a new versioned directory, original-file hashes, checks and aggregate outputs. It prints the new paths. It never trains a model, scores the consumed final test, assigns donors or sends outreach. Cleaning loads the exports into memory; allow several GB of working memory. Notebook reload cells refer to the saved runs from this workspace; on a fresh checkout, replace those paths with the new command outputs.

For only the extended EDA, given both validated inputs:

```sh
MPLBACKEND=Agg python -m analysis.extended_eda --cleaned-run data/cleaned/<run_id> --donor-run data/marts/<run_id>
```

For the notice-aware cleaning and refined model comparison, include `analysis/refined_cleaning.py`, `analysis/refined_comparison.py` and `analysis/test_refined_pipeline.py` in the checkout, then run:

```sh
python -m unittest analysis.test_refined_pipeline -v
python -m analysis.refined_comparison
```

This creates new versioned audit and comparison outputs without changing the original exports. Exclusion of corroborated copies follows the instructor's synthetic-data notice; similar matches require business review in real data. The refined comparison does not score the previously consumed final test. The implementation and detailed results are described in `analysis/refined_comparison_report.md`.

The earlier EDA reproduction commands reproduce the earlier analysis; they do not automatically apply the refined cleaning policy. Use the refined comparison workflow for the modeling results summarized above.

## Analysis scope

- Channels and payment methods: recorded cash mix, campaign concentration, date trends and subsequent giving among baseline donors. Unique donor counts overlap across channels; channel summaries are not acquisition rates or ROI.
- Donor segments: latest-window individual giving by current sustainer, donor-class and constituent-type labels. Current labels do not establish historical state.
- Viewing: recorded viewers, genre counts and row-level completion distributions. Missing records are not zero engagement. Two hypothetical July–June mappings are shown separately; neither is a confirmed fiscal convention.
- Cultivation: selected cohorts, portfolio capacity ratios and contact/holdout composition. Contact flags do not establish randomization or a causal effect.
- Earlier model artifacts remain historical. The final test is consumed; the refined comparison is exploratory validation, not a new independent final evaluation.

See `objectives.md` for goals and progress, `analysis/data_review.md` for source issues, and the executed notebook for calculations and findings. Pilot files are optional later work and are separate from the EDA objective.

## Collaboration

Track scripts, objectives, environment requirements, reports and the source-only notebooks. Keep raw exports, row-level derived data, local environments and executed notebook outputs out of the repository. Refresh each copy in `notebooks/` from its corresponding root notebook after edits by stripping execution outputs; preserve the executed working versions.

The project is hosted at [u1561309/pbs-utah](https://github.com/u1561309/pbs-utah). Review local changes with `git status` and `git diff`, pull the latest changes before editing, and use branches to review contributions. Collaborators need authorized access to the separate raw exports to reproduce results. Document assumptions alongside results.

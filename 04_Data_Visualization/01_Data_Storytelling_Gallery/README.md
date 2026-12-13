# Data Storytelling and Visualization Gallery

## Goal
Build a collection of clear, honest visualizations that answer a question rather than merely decorate a notebook.

## Chart selection guide
| Analytical question | Useful chart | Common caution |
|---|---|---|
| Compare categories | Bar/dot plot | Start bar axes at zero |
| Show a distribution | Histogram, box, violin | State binning and sample size |
| Relationship | Scatter, hexbin | Correlation is not causation |
| Change over time | Line chart | Preserve time order and gaps |
| Part-to-whole | Stacked bar | Too many segments reduce readability |
| Matrix patterns | Heatmap | Explain normalization and color scale |

## Storytelling template
1. Audience and decision to support.
2. One-sentence analytical question.
3. Data source, time window, units, and exclusions.
4. Main chart with descriptive title and labeled axes.
5. One key finding supported by visible evidence.
6. Caveats, uncertainty, and next analytical question.

## Quality checklist
- Use readable labels, meaningful units, and accessible contrast.
- Avoid 3D effects, misleading truncated axes, and unnecessary dual axes.
- Show denominators and sample sizes where relevant.
- Distinguish missing values from zero.
- Use consistent scales when comparing panels.
- Provide alt text or a text summary for important figures.

## Gallery projects
- Bangladesh demographic or public indicator trends using a cited open dataset.
- Customer segment profile comparison.
- Model confusion matrix and precision-recall curve.
- Time-series seasonality and anomaly visualization.

## Acceptance criteria
- [ ] Each figure has a question, source, and interpretation.
- [ ] Code to regenerate figures is included.
- [ ] Color is not the only channel encoding information.
- [ ] Chart choice and limitations are explained.
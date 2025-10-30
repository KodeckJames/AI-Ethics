# AI Ethics: Designing Responsible and Fair AI Systems

## Project Overview

This project evaluates AI ethics principles, identifies and mitigates biases in AI systems, and applies ethical frameworks to real-world scenarios. The focus is on **Facial Recognition in Policing** and analyzing bias in criminal justice algorithms using the COMPAS dataset.

## Theme

**"Designing Responsible and Fair AI Systems"**

## Objectives

1. **Analyze Ethical Risks**: Examine the ethical implications of facial recognition systems in policing
2. **Identify Bias**: Use AI Fairness 360 to detect and measure bias in AI systems
3. **Apply Ethical Frameworks**: Utilize EU Ethics Guidelines for Trustworthy AI
4. **Propose Solutions**: Recommend policies for responsible AI deployment

## Case Study: Facial Recognition in Policing

### Scenario

A facial recognition system misidentifies minorities at higher rates, leading to potential wrongful arrests and privacy violations.

### Tasks

- Discuss ethical risks (wrongful arrests, privacy violations, discrimination)
- Analyze bias patterns using COMPAS dataset
- Conduct fairness audit using AI Fairness 360
- Recommend policies for responsible deployment

## Project Structure

```
AIEthics/
├── README.md                          # Project documentation
├── requirements.txt                   # Python dependencies
├── ai_ethics_analysis.ipynb          # Main Jupyter notebook with analysis
├── ethical_analysis.md               # Detailed ethical analysis document
├── data/                             # Dataset directory
│   └── compas-scores-two-years.csv  # COMPAS dataset (to be downloaded)
├── src/                              # Source code
│   ├── fairness_audit.py            # Fairness metrics implementation
│   └── data_preprocessing.py        # Data loading and preprocessing
└── outputs/                          # Generated visualizations and reports
    └── visualizations/              # Charts and graphs
```

## Tools & Technologies

### Libraries

- **AI Fairness 360** (AIF360): IBM's toolkit for detecting and mitigating bias
- **Pandas**: Data manipulation and analysis
- **NumPy**: Numerical computing
- **Matplotlib & Seaborn**: Data visualization
- **Scikit-learn**: Machine learning utilities

### Datasets

- **COMPAS**: Correctional Offender Management Profiling for Alternative Sanctions
  - Source: ProPublica's Analysis
  - Contains recidivism risk scores with demographic information

### Frameworks

- **EU Ethics Guidelines for Trustworthy AI**
  - Human agency and oversight
  - Technical robustness and safety
  - Privacy and data governance
  - Transparency
  - Diversity, non-discrimination and fairness
  - Societal and environmental well-being
  - Accountability

## Setup Instructions

### Prerequisites

- Python 3.8 or higher
- pip package manager
- Jupyter Notebook or JupyterLab

### Installation

1. **Clone or navigate to the project directory**

   ```bash
   cd c:\Projects\AIEthics
   ```

2. **Create a virtual environment (recommended)**

   ```bash
   python -m venv venv
   source venv/Scripts/activate  # On Windows with bash
   ```

3. **Install dependencies**

   ```bash
   pip install -r requirements.txt
   ```

4. **Download COMPAS dataset**
   - The notebook includes code to automatically download the dataset
   - Alternatively, download from: https://raw.githubusercontent.com/propublica/compas-analysis/master/compas-scores-two-years.csv

### Running the Analysis

1. **Start Jupyter Notebook**

   ```bash
   jupyter notebook
   ```

2. **Open `ai_ethics_analysis.ipynb`**

3. **Run all cells** to execute the complete analysis

## Key Analysis Components

### 1. Fairness Metrics

- **Disparate Impact**: Ratio of positive outcomes between protected and reference groups
- **Equal Opportunity Difference**: Difference in true positive rates
- **Statistical Parity Difference**: Difference in positive prediction rates
- **Average Odds Difference**: Average of TPR and FPR differences

### 2. Visualizations

- Demographic distribution analysis
- Recidivism rate comparisons by race
- Fairness metric dashboards
- Confusion matrix comparisons
- ROC curves by demographic groups

### 3. Ethical Analysis

- Privacy violations and surveillance concerns
- Wrongful arrest risks
- Discrimination and bias patterns
- Accountability gaps
- Transparency issues

### 4. Policy Recommendations

- Technical safeguards
- Governance frameworks
- Impact assessments
- Community oversight mechanisms
- Legal and regulatory requirements

## Expected Outputs

1. **Jupyter Notebook**: Complete analysis with code, visualizations, and commentary
2. **Ethical Analysis Document**: Detailed discussion of ethical implications
3. **Visualizations**: Charts showing bias patterns and fairness metrics
4. **Policy Recommendations**: Actionable guidelines for responsible AI deployment

## References

- ProPublica COMPAS Analysis: https://www.propublica.org/article/machine-bias-risk-assessments-in-criminal-sentencing
- AI Fairness 360: https://aif360.mybluemix.net/
- EU Ethics Guidelines: https://digital-strategy.ec.europa.eu/en/library/ethics-guidelines-trustworthy-ai
- Facial Recognition and Bias Studies: Various academic papers on algorithmic fairness

## License

This is an educational project for learning purposes.

## Author

AI Ethics Assignment - October 2025

# Rule-based car evaluation

Run:
    pip install pandas numpy scipy scikit-learn matplotlib
    python run_experiments.py      # takes a few minutes

- expert_system.py: Algorithm 1 (hand-written rules)
- rule_induction.py: Algorithm 2 (sequential covering)
- run_experiments.py: all experiments, tables and figure
- car.csv: UCI Car Evaluation data, 1,728 rows (https://doi.org/10.24432/C5JP48, CC BY 4.0);
  this copy came from github.com/Shah-Aayush/ML-analysis-on-Car-Evaluation-Dataset
- results.json, induced_rules.txt, sample_predictions.csv, learning_curve.png: outputs

## AI use
Claude generated the Python code and this README.
Anthropic (2026) Claude (Claude Sonnet 5.5) [Large language model]. Available at: https://claude.ai (Accessed: 9 December 2026).

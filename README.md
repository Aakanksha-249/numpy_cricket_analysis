# 🏏 IPL Batting Analysis — NumPy Project
A cricket batting stats analyser built with Python and NumPy.
Simulates ball-by-ball data for 8 batsmen and computes detailed performance metrics.

####
Features
- Ball-by-ball stats: runs, strike rate, boundaries, dot ball %
- Consistency Score using standard deviation (`np.std`)
- Best Ball Number — which delivery each batsman scored most on (`np.argmax`)
- Pressure Index — did the batsman accelerate in the last 10 balls?
- 2D NumPy team matrix for squad-level analysis
- Scorecard sorted by strike rate
- Auto-saves report to `batting_report.txt`

#### How to Run
pip install numpy
python Cricket_stats_analyzer.py

#### Sample Output
See `batting_report.txt` for a pre-generated report.

#### What I Learned
- NumPy array creation, boolean masking, axis operations
- 1D and 2D array manipulation
- Using NumPy only where it adds value — not forcing it
- Structuring a data analysis project with clean functions

#### Built by 
Aakanksha — Data Analytics learner

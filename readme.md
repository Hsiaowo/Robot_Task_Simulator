This is a personal project used for practicing the use of MATLAB as a prototyping and analysis tool. 
System Structure: 
robot-task-sequencing/
│
├── data/
│   ├── demonstrations.csv
│   ├── candidate_sequences.csv
│
├── matlab/
│   ├── main_simulation.m
│   ├── applyAction.m
│   ├── initializeState.m
│   ├── analyzePatterns.m
│   ├── evaluateSequences.m
│   └── plotTransitions.m
│
├── python/
│   ├── convert_demo_json_to_csv.py
│   ├── generate_trials.py
│   └── validate_sequences.py
│
├── cpp/
│   └── sequence_validator.cpp
│
├── results/
│   ├── summary_tables.csv
│   ├── transition_matrix.csv
│   └── plots/
│
└── README.md

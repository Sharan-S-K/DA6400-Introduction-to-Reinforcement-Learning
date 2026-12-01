# DA6400: Introduction to Reinforcement Learning

Team coursework for IIT Madras DA6400, organized by assignment. See the contribution breakdown below for each team member's work.

## Assignments and results

| Assignment | Code and setup | Plots and videos |
| --- | --- | --- |
| 1: GridWorld and Acrobot SARSA/Q-learning | [GridWorld](assignment1/Q1/README.md), [TD control](assignment1/Q2/README.md) | 19 original PNGs are included alongside the corresponding scripts; see the [plot index](RESULTS.md#assignment-1). |
| 2: MountainCar DQN | [DQN experiments](assignment2/Codes/README.md) | Original [plots](https://drive.google.com/drive/folders/1XFDT31MAbt7aqMNhy_8qzBGd9P8CSWRK) and [videos](https://drive.google.com/drive/folders/1N_LR0zw5zsRY0RnB1h6jj2e3LPjAt6hq) are hosted on Google Drive. |
| 3: SAC, DQN and preference-based RL | [Experiment guide](assignment3/README.md) | [17 original plots](assignment3/Analysis/Plots/) are included; the [original submission folder](https://drive.google.com/drive/folders/1bFJlf5yDnD5-TVN5npvUZ4HZAaHsgp9U) contains the analysis videos and submission ZIP. |

Each assignment has its own dependencies and working-directory instructions. Follow its README before running code. This repository includes the original plots listed below, but not PDF reports, model checkpoints or course handouts. Videos are linked from Drive rather than stored in Git.

## Contributions

The following task allocations are reproduced from the Contribution sections of the submitted reports. Each member implemented and documented the tasks assigned to them; the reports also record collaborative review of the final code and report.

- **Assignment 1:** Sharan SK implemented and documented Gridworld Q1 and Q2, and TD Control Q5. Divyasupreta B B handled Gridworld Q3 and Q4 and contributed to TD Control Q4 analysis. Ayush Pandya handled TD Control Q1, Q2 and Q3.
- **Assignment 2:** Sharan SK worked on Q1, Q2, Q3 and Q4(a). Ayush Pandya worked on Q4(b), Q4(c) and Q4(d).
- **Assignment 3:** Sharan SK worked on Q2.1 and Q2.2(1, 2 and 3). Ayush Pandya worked on Q2.2(4), Q2.3 and Q3 (PEBBLE).

The question numbers above follow the original assignment/report notation. The reports are not included in this repository. Contributions to shared utilities are not allocated further here because the reports do not provide a file-by-file authorship breakdown. The SAC adapter files use the separately referenced [pytorch_sac implementation](https://github.com/denisyarats/pytorch_sac); follow the setup instructions for those experiments.

## Interactive demo

[Launch the GridWorld Policy Explorer](https://sharan-s-k.github.io/DA6400-Introduction-to-Reinforcement-Learning/).

The demo runs value iteration in your browser, lets you change the discount factor and water status, and animates stochastic policy rollouts. It needs no backend or install step. The browser demo is separate from the original Python assignment submission.

[View the demo source](web/gridworld/index.html). GitHub Actions deploys the `web/gridworld/` directory to GitHub Pages whenever it changes on `main`.

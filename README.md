# Mohamed Aziz Mrad

Second-year Mathematics and Computer Science student at **Sorbonne Université**.
First-year average: **17.77/20**. Interested in numerical optimization, machine learning, and algorithms.

[Email](mailto:Mohamed_Aziz.Mrad@etu.sorbonne-universite.fr)

## Selected projects

### [Numerical optimization and logistic regression](https://github.com/Mrad-MedAziz/numerical-optimization-ml)

An independent study that began with NumPy implementations of OLS and logistic regression after studying Stanford CS229.

- Compared gradient methods and damped Newton updates on synthetic datasets, including a comparison at a common objective-gap threshold.
- Investigated whether small gradients indicate convergence on separable data, tracking loss, parameter growth, geometric margin, and distance to a hard-margin SVM direction.
- Followed unexpected finite-time behavior with support-vector checks, a gradient-contribution diagnostic, shared-step clearance experiments, and an L2-regularized comparison.
- Checked gradients, QP references, stopping records, and control problems. The published directional convergence result is attributed to Soudry et al. (2018).

**Tools:** Python, NumPy, Matplotlib, and Gurobi for the SVM reference.

[Technical report](https://github.com/Mrad-MedAziz/numerical-optimization-ml/blob/main/docs/separable-data.pdf)

### [Predicting penalty direction from player history and pre-contact movement](https://github.com/Mrad-MedAziz/penalty-direction-prediction)

Can a goalkeeper predict a shot better by knowing the taker’s previous penalties? I tested this on 485 penalties from 169 returning takers in StatsBomb Open Data, using only earlier kicks for each forecast. Adding the taker’s history to the population forecast gave no clear improvement in log loss.

I also reviewed penalty footage frame by frame, marking body positions by hand to study head position, torso lean, and leg and foot movement relative to the ball. One question emerged: does the same torso lean signal a different shot direction depending on the player’s distance from the ball? I’m independently expanding the video database to test whether these cues predict direction on new kicks.

Python · 62 automated tests · Reproducible reports

### [Baseball salary modelling](https://github.com/Mrad-MedAziz/Baseball-salary-econometrics)

A three-person supervised course project at Sorbonne Université, examining associations between performance, career duration, and salary for 263 baseball hitters. **Grade: 95/100.**

- Shared and rotated coding, analysis, interpretation, report writing, and progress presentations over three months, adapting instructor-provided R code.
- Compared OLS models of log-salary; the combined model explained 62.1% of in-sample log-salary variance (adjusted R²: 0.617).
- Examined residual structure and normality. The study does not establish causal effects or held-out predictive performance.

**Tools:** R and base-R graphics; RStudio.

## Background

- Mathematics and Computer Science double degree, expected graduation **June 2028**.
- Coursework in analysis and topology, linear algebra, discrete mathematics, algorithms and data structures.
- Programming experience in **Python, R, C, and Java**.
- Mathematics teaching at SAM Academy, working with approximately **40 students per week**.

## Academic distinctions

- **National Mathematics Games, Tunisia:** individual gold medals, high-school category, 2023 and 2024.
- **SAT:** 1490/1600, including Mathematics 790/800.

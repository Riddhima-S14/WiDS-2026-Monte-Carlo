# WiDS 6.0

## Can You Beat the House? Blackjack, Betting Strategies and the Mathematics of Casino Games

Welcome, everyone! This document will serve as our central hub for the project. Here you will find the weekly plan, learning resources, and assignments.

#### **The 4-Week Journey (+ Optional Week 0)**

Our project is a structured journey designed to take you from Python fundamentals to running an independent statistical audit of casino-style games.

- **Week 0 (Optional): Python Toolbox:** Become comfortable with NumPy arrays, random number generation, and basic plots.
- **Week 1: Monte Carlo Simulation:** Use simulation to estimate probabilities and expected outcomes, and understand sampling error and confidence intervals.
- **Week 2: Hypothesis Testing & Game Audits:** Decide whether game results show convincing evidence of bias or can be explained by random chance.
- **Week 3: Blackjack, Card Counting & Betting Systems:** Build a Blackjack simulator and evaluate basic strategy, Hi-Lo card counting, and betting systems like Martingale.
- **Week 4: Final Project — The Casino Audit:** Design and carry out an independent statistical investigation with a pre-registered hypothesis and reproducible simulator.

#### **NOTE:** Week 0 and several exploration tasks across the assignments are optional. If you are already comfortable with NumPy and Matplotlib, you may skip Week 0. However, we recommend working through the extra exercises since they build strong intuition for statistical reasoning and simulation design.

---

### **Week 0 (Optional): Python Toolbox**

**Objective:** By the end of this week, you will be comfortable with NumPy arrays, random number generation, and basic Matplotlib plots. You will practise creating and slicing arrays, generating random dice rolls, plotting frequencies, and observing how running averages settle as the number of trials increases.

#### **Part 1: Learning Resources**

This is mainly for those new to Python, NumPy, and Matplotlib. Your goal is to go through these tutorials to get comfortable with core operations—you don't need to memorize everything.

For those who are already proficient in Python and NumPy, you may directly skip to Week 1.

- **Python Basics (for those new to the language):**
  - **Tutorial:** ([FreeCodeCamp Tutorial Video](https://www.youtube.com/watch?v=eWRfhZUzrAc))
  - **Reference:** The Official Python Tutorial ([docs.python.org](https://docs.python.org/3/tutorial/index.html))
  - **Focus on:** Basic syntax, functions, loops, and working with data structures.

- **NumPy - The Core of Scientific Computing:**
  - **Tutorial:** ([FreeCodeCamp Tutorial Video](https://www.youtube.com/watch?v=QUT1VHiLmmI))
  - **Resource:** NumPy: The absolute basics for beginners ([numpy.org](https://numpy.org/doc/stable/user/absolute_beginners.html))
  - **Focus on:** Creating arrays, indexing, slicing, boolean masking, and **vectorization** so your simulations run fast without slow Python loops.

- **Git & GitHub - How You'll Get and Save Your Work:**
  - **Guide:** [`week0/git_basics/README.md`](week0/git_basics/README.md)
  - **Focus on:** Forking this repo, committing and pushing your work, and pulling in each new week's material.

- **Matplotlib - Our Visualization Tool:**
  - **Tutorial:** ([FreeCodeCamp Tutorial Video](https://www.youtube.com/watch?v=3Xc3CA655Y4))
  - **Resource:** Pyplot Tutorial ([matplotlib.org](https://matplotlib.org/stable/tutorials/pyplot.html))
  - **Focus on:** Making basic bar charts, histograms, and line plots (`plt.plot()`, `plt.bar()`, `plt.hist()`).

#### **Part 2: Assignments**

An introductory notebook (`00_python_toolbox.ipynb`) is uploaded in the `week0` directory of this repository. You will simulate fair dice rolls, plot relative frequencies, and observe the Law of Large Numbers in action.

There is also a short Git assignment ([`week0/git_basics/assignment.md`](week0/git_basics/assignment.md)) that sets up the fork you'll use for the rest of the project. **We strongly recommend doing it even if you skip the rest of Week 0.**

#### **Part 3: Submission**

Week 0 is optional and ungraded, though completing it ensures your Python environment (`numpy`, `pandas`, `matplotlib`, `scipy`, `jupyter`) is set up and ready for Week 1.

---

### **Week 1: Monte Carlo Simulation — Probability in Practice**

**Objective:** This week we use code to estimate probabilities and expected outcomes, and understand how simulation accuracy improves as the number of trials grows. You will also learn how to quantify uncertainty using standard errors and confidence intervals.

#### **Part 1: Learning Resources**

- **Probability & Expected Value Foundations:**
  - **Visuals:** [Seeing Theory: Brown University](https://seeing-theory.brown.edu/) (Chapters on Basic Probability & Expectation)
  - **Focus on:** Sample spaces, conditional probability, expected value, and the Law of Large Numbers.

- **Monte Carlo Simulation (The Concept):**
  - **Video:** [Estimating Pi using Monte Carlo Simulation](https://www.youtube.com/watch?v=ELetCV_wX_c) (5 mins). A visual introduction to turning random points into probability and area estimates.
  - **Focus on:** Setting fixed random seeds (`np.random.default_rng(seed=...)`) so your stochastic experiments are reproducible.

- **Uncertainty & Confidence Intervals:**
  - **Focus on:** How standard error scales with $1/\sqrt{N}$ and why small sample sizes can make losing games look profitable by sheer luck.

#### **Part 2: Assignments**

Two Jupyter notebooks are uploaded in the `week1` directory of this repository:
- **Notebook 1 (`01_monte_carlo_classics.ipynb`):** Dice and coin streak simulations, the Monty Hall problem, the Birthday problem, and estimating $\pi$ using random points—comparing simulated results with exact analytical probabilities.
- **Notebook 2 (`02_sampling_error_and_confidence_intervals.ipynb`):** Exploring expected value, sampling error, and 95% confidence intervals, and observing how sample size affects estimation accuracy.
- **The Golden Rule:** Always use reproducible random seeds and verify your code against simple analytical formulas before running large simulations.


---


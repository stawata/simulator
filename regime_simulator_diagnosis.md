
# Synthetic Market-Data Generator — General Explanation

FDS_regime_adaptive_MoE
Let's look at the code from a more general perspective. Instead of focusing on every individual line, I want you to understand what each function does, why it exists, what it receives, and what it returns.

The purpose of this Python file is to create a synthetic financial dataset that imitates a market with three different economic conditions:
- Bull market.
- Bear market.
- High-volatility market.
It generates the returns of the S&P 500 (SPX) and five additional assets, each with a different correlation to the SPX.

This dataset will later be used to train and evaluate your Mixture of Experts (MoE).
1. General structure of the code
The code has six main components:
Program architecture
1. Configuration
   
   Defines the simulation parameters: assets, correlations, regimes, volatility and dates.
2. _validate_configuration()
   
   Checks that the configuration is mathematically valid.
3. simulate_regimes()
   
   Generates the sequence of market regimes using a Markov chain.
4. simulate_market_data()
   
   Generates SPX returns, asset returns and the final dataset.
5. correlation_report()
   
   Evaluates whether the simulated assets have the expected correlations with SPX.
6. main()
   
   Executes the complete process and saves the results into a CSV file.

The logical order is:
\[
\text{Configuration}
\rightarrow
\text{Validation}
\rightarrow
\text{Regimes}
\rightarrow
\text{Returns}
\rightarrow
\text{Validation of results}
\rightarrow
\text{CSV}
\]


2. Configuration: defining the simulation environment
Before generating data, we need to define the characteristics of our artificial market.

There are four important configuration blocks.
A. Asset correlations
ASSET_TARGET_CORRELATIONS = {    "Asset_1": 0.90,    "Asset_2": 0.75,    "Asset_3": 0.60,    "Asset_4": 0.40,    "Asset_5": 0.25,}



Definition: A dictionary that defines the desired correlation between each asset and the SPX.

General idea: We want five assets that behave differently in relation to the market.

For example, Asset 1 follows the SPX closely, whereas Asset 5 has more independent movements.
B. Regime names
REGIME_NAMES = {    0: "bull",    1: "bear",    2: "high_volatility",}



Definition: A mapping between numerical regime identifiers and descriptive names.

General idea: Instead of working with labels such as 0, 1 and 2, we can identify the market conditions more easily.
C. Transition matrix
TRANSITION_MATRIX = np.array([    [0.96, 0.02, 0.02],    [0.03, 0.94, 0.03],    [0.05, 0.05, 0.90],])



Definition: A matrix containing the probabilities of transitioning from one market regime to another.

General idea: It determines how persistent each market condition is.

For example, if the market is currently bullish, there is a 96% probability that it remains bullish in the next period.
D. SPX regime parameters
SPX_REGIME_PARAMETERS = {    0: {"mean": 0.0006, "volatility": 0.008},    1: {"mean": -0.0007, "volatility": 0.012},    2: {"mean": 0.0000, "volatility": 0.020},}



Definition: A dictionary containing the expected return (mean) and standard deviation (volatility) of SPX returns for each regime.

General idea: The SPX behaves differently depending on the current market condition.
Regime	Expected daily return	Daily volatility
Bull	+0.06%	0.8%
Bear	-0.07%	1.2%
High volatility	0%	2.0%

These are illustrative parameters, not estimated market statistics.

3. SimulationConfig: grouping all the parameters
@dataclassclass SimulationConfig:    n_periods: int = 5_000    start_date: str = "2010-01-01"    frequency: str = "B"    seed: int = 42    beta: float = SPX_BETA    asset_correlations: Mapping[str, float] | None = None



Definition: A data class that stores all the parameters required to execute the simulation.

General idea: Instead of passing many individual parameters to different functions, we group them into one configuration object.

For example:
config = SimulationConfig(    n_periods=5000,    seed=42,    beta=1.0,)



Now we can pass config to the main simulation function.

This makes the code easier to maintain and modify.

4. Explanation of each function
This is the most important part.
Function 1: _validate_configuration()
def _validate_configuration(    correlations,    transition_matrix) -> None:



Validation function
Definition: Checks that the simulation parameters satisfy the mathematical requirements before generating the data.

What does it receive?
- correlations: dictionary containing the five target correlations.
- transition_matrix: matrix containing the transition probabilities.
What does it do?

It checks five conditions:
1. There must be exactly five assets.
2. Every correlation must be between 0 and 1.
3. The transition matrix must have dimensions 3 × 3.
4. Every row must sum to 1.
5. Probabilities cannot be negative.
What does it return?

Nothing (None). It either finishes successfully or raises an error.

Why do we need it?

To prevent the simulation from running with incorrect parameters.

Think of it as a quality-control checkpoint before production starts.

Function 2: simulate_regimes()
def simulate_regimes(    n_periods,    rng,    transition_matrix=TRANSITION_MATRIX,    initial_regime=0) -> np.ndarray:



Market-state generator
Definition: Generates a sequence of market regimes using a three-state Markov chain.

What does it receive?
- n_periods: number of days to simulate.
- rng: random number generator.
- transition_matrix: probabilities of changing regimes.
- initial_regime: starting market regime.
What does it do?

It starts in the bull regime and generates the next regime based on the transition probabilities.

For example:
Day 1: Bull
Day 2: Bull
Day 3: Bull
Day 4: Bear
Day 5: Bear
Day 6: High volatility
Day 7: High volatility


Each new state depends on the previous state.

What does it return?

A NumPy array containing the regime number for every simulated day.

For example:
[0, 0, 0, 1, 1, 2, 2]



Why do we need it?

Because the SPX must behave differently depending on the current market environment.

This function creates the underlying market conditions that drive the rest of the simulation.

Function 3: simulate_market_data()
def simulate_market_data(    config: SimulationConfig | None = None) -> pd.DataFrame:



Main simulation function
Definition: Generates the complete synthetic financial dataset, including SPX returns, five asset returns, dates and regime labels.

What does it receive?

A SimulationConfig object containing all the simulation parameters.

What does it do?

This function has four major responsibilities.
Step 1. Initialize the simulation
- Load the configuration.
- Validate the parameters.
- Initialize the random number generator.
- Call simulate_regimes() to obtain the market states.

Step 2. Generate SPX returns
- Identify which days belong to each regime.
- Apply the corresponding mean and volatility.
- Generate daily returns using a Normal distribution.

Step 3. Generate the five assets
- Iterate through the five assets.
- Calculate the required residual volatility.
- Generate independent random residuals.
- Combine SPX returns and residuals using the beta model.

Step 4. Assemble the dataset
- Generate business-day dates.
- Create a Pandas DataFrame.
- Add numerical and descriptive regime labels.

What does it return?

A Pandas DataFrame containing:
date
SPX
Asset_1
Asset_2
Asset_3
Asset_4
Asset_5
regime
regime_name


Why do we need it?

This is the function that actually creates the financial data used in your project.

It combines all the previous components into one complete dataset.

Function 4: correlation_report()
def correlation_report(    data: pd.DataFrame,    asset_names: list[str] | None = None) -> pd.DataFrame:



Evaluation function
Definition: Calculates the realized Pearson correlation between each asset and the SPX.

What does it receive?
- data: the simulated DataFrame.
- asset_names: optional list of assets to evaluate.
What does it do?

For every asset, it calculates:
data[asset].corr(data["SPX"])



This measures how strongly each asset moves together with the SPX.

What does it return?

A DataFrame containing the realized correlations.

For example:
Asset	Realized correlation
Asset 1	0.89
Asset 2	0.74
Asset 3	0.61
Asset 4	0.39
Asset 5	0.26

Illustrative results.

Why do we need it?

To verify that the generated data approximately follows the intended correlation structure.

It is a diagnostic tool: it evaluates the simulation rather than generating new market data.

Function 5: main()
def main() -> None:



Execution function
Definition: Coordinates the entire simulation process and saves the generated dataset.

What does it do?
1. Creates the simulation configuration.
2. Calls simulate_market_data().
3. Creates the output directory.
4. Saves the DataFrame as a CSV.
5. Prints the realized correlations.
6. Prints the distribution of market regimes.
What does it return?

Nothing. Its purpose is to execute the complete workflow.

Why do we need it?

It provides a single entry point to run the entire program instead of manually calling every function.

5. How the functions interact
Let's put everything together.
SimulationConfig

Stores parameters and assumptions

_validate_configuration()

Checks the input parameters

simulate_regimes()

Generates the market-state sequence

simulate_market_data()

Generates SPX and five asset returns

correlation_report()

Checks the resulting correlations

main()

Coordinates execution and saves CSV


One technical clarification: main() calls simulate_market_data() and correlation_report(). Inside simulate_market_data(), _validate_configuration() and simulate_regimes() are called. The diagram represents the logical workflow, not the exact order of function calls.
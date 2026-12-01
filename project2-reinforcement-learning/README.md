# Project 2: Reinforcement learning from logged data

Given only logged transitions (state, action, reward, next state) from three environments, the goal is a policy that collects as much reward as possible. I finished **8th of about 600 students**.

The best results came from working out how the data was generated and rebuilding the transition model from those rules, rather than from bigger reinforcement learning methods.

## Approach

**Small** (`small.ipynb`): a 10×10 grid with 4 actions.
- Maximum-likelihood model from counts, then value iteration.
- Later rebuilt the model from the movement rules I found (the intended move happens about 64% of the time).

**Medium** (`medium.ipynb`): 50,000 states, many never seen in the data.
- Tried count-based value iteration with nearest-neighbour filling, kernel smoothing and fitted Q-iteration with a small PyTorch network.
- What worked was decoding position and velocity from the state number and building two small tables, one for the velocity change and one for the position change, from the data. With two edge rules, they give transitions for all 50,000 states. Then value iteration with a discount just below 1, so that reaching the goal sooner is worth more.

**Large** (`large.ipynb`): 500 states appear in the data.
- Count-based value iteration as a baseline.
- Then found the structure in the state IDs (5 floors of 10×10 cells, with some actions working as portals between floors) and rebuilt the model from those rules.

## Results (leaderboard score, higher is better)

| Dataset | Method | Score |
|---|---|---|
| Small | Counts + value iteration | 33.06 |
| Small | Rule model + value iteration | **33.24** |
| Medium | Counts + value iteration + nearest-neighbour fill | 102.9 |
| Medium | Counts + value iteration + kernel smoothing | 76.7 |
| Medium | Fitted Q-iteration (PyTorch) | below zero |
| Medium | Rule model + value iteration | **172.7** |
| Large | Counts + value iteration | 5,453.5 |
| Large | Rule model + value iteration | **5,655.6** |

## Running it

Python with pandas and NumPy; `medium.ipynb` also uses PyTorch.

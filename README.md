# COP31 Smart Waste Valorization System

**Multi-criteria waste-to-school matching**
Quasar Team · COP31 project

A single-page web prototype that matches industrial waste from factories with schools that could process it. The user
enters waste batches and schools, and the page ranks the three best schools for each batch with a score from 0 to 100.
The interface is in Turkish.

## What it does

| Part | What you can do |
|---|---|
| **Add waste** | Enter factory name and city, waste type (plastic, metal, glass, paper, electronics, textile, organic), amount in kg, quality and hazard risk. |
| **Manage schools** | Enter school name and city, the waste types it specializes in, monthly capacity (kg/month) and past reliability. |
| **Analyze** | Press the analyze button to get the top 3 matches per waste batch with a score breakdown. |

## How the score works

Each waste–school pair gets a weighted average of six criteria, each on a 0–100 scale:

| Criterion | Weight | Rule |
|---|---|---|
| Waste type match | 30 % | High if the school specializes in the type, low otherwise. |
| Amount vs. capacity | 25 % | Best when the batch is 30–80 % of monthly capacity. |
| Hazard safety | 15 % | 100 minus the hazard risk. |
| Distance | 15 % | Based on the city pair, higher when closer. |
| Reliability | 10 % | The school's past success rate. |
| Quality | 5 % | The waste quality value. |

The final score is clamped to 0–100, and the three highest scores are shown.

## Running it

No build step and no dependencies. Open `index.html` in a browser, or serve the folder:

```sh
python3 -m http.server 8000
```

Then open <http://localhost:8000/>.

## Limitations

This is a prototype, not a decision tool.

- **Data is not saved.** Wastes and schools live in memory and disappear on reload.
- **Distances are a lookup table.** Only İstanbul, İzmir and Ankara pairs are listed. Every other city pair uses a fixed
  300 km default.
- **The type score has random noise.** A random value is added inside the type-match score, so the same input can give
  slightly different scores between runs.
- **It is a weighted average, not fuzzy logic.** The code defines a `FuzzyLogicEngine` class and a membership function,
  but the score does not call the membership function.
- **Weights are hand-chosen** and have not been tuned or validated against real matches.

## Built with

HTML, CSS and vanilla JavaScript in one file.

## License

No license file has been added yet.

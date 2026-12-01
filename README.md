# Cleveland-McGill Graphical Perception Experiment

## Experiment

[Open the experiment](https://wpi-simontong.github.io/a3-experiment/) or [view its results](https://wpi-simontong.github.io/a3-experiment/analysis.html).

This experiment asks participants to estimate what percentage the smaller of two marked values is of the larger. It compares three visual encodings: dot position, stacked-bar height, and square area. Each randomized session contains 60 trials: 20 per visualization.

![Screenshot of a dot-plot estimation trial](img/experiment-dots-screenshot.png)

![Screenshot of a stacked-bar estimation trial](img/experiment-stacked-bar-screenshot.png)

![Screenshot of a square-area estimation trial](img/experiment-square-screenshot.png)

## Results

### 0-Standardized Scaled Results
The README recommended scaling exactly correct answers (-3) to 0:
![Screenshot of 0-Standardized Results](img/0-standardized.png)

### Cleveland-McGill Scale Results
To compare our results to the original Cleveland-McGill results, we will use the same scaling they did so keeping the -3:
![Screenshot of -3-Standardized Results](img/-3-standard.png)

### Original Cleveland-McGill Results
![Screenshot of Cleveland-McGill Results](img/cleveland-results.png)

### Comparison & Analysis

## Technical achievements

- Used D3.js to create SVG charts from randomized five-value datasets. Each session shuffles a balanced schedule of 60 trials (20 per visualization), selects two values to mark, and applies spacing checks to keep the marks distinguishable.
- Integrated Supabase for response storage and retrieval. On completion or early submission, each response is saved with a participant ID, trial number, visualization, true percentage, and reported percentage. The database schema adds a participant/trial composite key and a creation timestamp; retrieval is ordered by participant and trial.
- Calculated Cleveland-McGill log2Error using the absolute difference in percentage points and the `1/8` offset; exact-match scores of -3 are changed to 0, included a graph with the -3 scores unchanged as well.
- Built an analysis view that groups responses by visualization, ranks their mean log2Error from lower (better) to higher, and plots 95% bootstrap confidence intervals using 2,000 resamples of trial responses. Hovering over a point reveals its mean and interval; the response table can be sorted by each column.
- Added empty-data and database-load error messages to the analysis view, and validation that rejects missing or out-of-range answers. The Supabase schema checks for duplicate participant/trial rows.
- Configured GitHub Actions to deploy the site to GitHub Pages on pushes to `main`, supplying the Supabase configuration from repository secrets at deployment time.

## Design achievements

- Compared three encodings—dot position, stacked-bar segment height, and square area—using the same estimate-the-smaller-as-a-percentage-of-the-larger task. High-contrast marks emphasize the data rather than decoration.
- Added a pre-test tutorial with example images, explanations, and a 1-of-3 progress indicator. The test can begin after participants advance through the examples.
- Added a trial counter, required percentage answers, and a confirmation before early submission. Participants cannot return to previous trials.
- At the end, the participant summary reports the average signed difference from the true percentage for each visualization, indicating whether answers tended to be higher or lower. This is directional feedback, not average absolute error; positive and negative errors can cancel.
- Designed responsive layouts for narrow screens, labeled the experiment controls and regions, and added accessible expanded/collapsed state to the results-graph toggle.
- Kept the results graph hidden until requested and made the response table sortable to help visitors browse the results.
- Consistent color theme and styling was implemented. #433c78 was our accent color, and the rest were neutrals.

## Resources
- https://dl.acm.org/doi/10.1145/1753326.1753357
- https://www.tandfonline.com/doi/abs/10.1080/01621459.1984.10478080
- https://www.loom.com/share/636660b72d00436a8ae910f91d67a0c7

- https://d3-graph-gallery.com/graph/line_confidence_interval.html
- https://d3-graph-gallery.com/scatter.html


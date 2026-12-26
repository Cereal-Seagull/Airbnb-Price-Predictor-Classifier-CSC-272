# Revamp roadmap

This roadmap turns the original course notebook into a reproducible machine-learning project. It is intentionally ordered: establish what is being predicted and how it will be measured before optimizing models or building a user interface.

## Current baseline

- **Format:** one exploratory Google Colab notebook.
- **Data:** historical December 2023 Inside Airbnb listings for Chicago, the District of Columbia, Los Angeles, New York City, and San Francisco; raw files are not included.
- **Target:** At least four (4) city-relative nightly-price categories (`Lowest`, `Lower`, `Higher`, `Highest`) derived from each city's average price.
- **Experiments:** custom Euclidean and cosine KNN, custom Naive Bayes-style classification, majority-class and random baselines.
- **Evaluation:** notebook calculations for accuracy and per-class precision, recall, and F1.
- **Known blockers:** data frames were assumed to exist before use; Google Colab/Drive is hard-coded; full pairwise distance matrices are reported to crash for some cities; dependencies and data setup were not fully declared.

## Now, with the implementation of the data-analysis-code folder:
- `data-cleaner.ipynb` reads every file in `../airbnb-datafiles/`, derives city and state from a `state-city-AB-Listings date.csv` filename pattern, concatenates the listings, and drops rows missing `price`.
- The cleaner derives bedroom, bathroom, and shared-bath indicators from listing names, and calculates per-city numeric averages. Other features such as `actual minimum price` (calculated as `minimum_nights * price`) and a studio parser are created/defined but not utilized by models for simplicity and not confusing the models.
- `data-analysis.ipynb` defines four labels using each city's average price: `< 0.5×` average is `Lowest`, `0.5×` to `< 1×` is `Lower`, `1×` to `< 2×` is `Higher`, and `≥ 2×` is `Highest`. It uses location, room details, city/state, and room-type dummy columns as features, then makes a seeded 80/20 random train-test split and exports them as separate importable CSV files.
- Those city averages - and thus the category boundaries - are computed before the split, so held-out prices influence the target definition.
- The KNN notebook tests for nearest neighbors for `k = {1, 5, 10, 15, 20, 50}`. Its Euclidean path includes one-hot-encoded target labels in the distance (categorical) features, constructs a dense test-by-train similarity matrix, and contains incomplete alternative scoring code. 
- The Cosine Similarity algorithm currently has inconsistent train/test matrix orientation; the separate legacy example samples 30% of the data.
- Current visible execution and scoring cells only runs on Chicago's data; headings for the other four cities are present, but are not fully established yet.

## Milestones

### 1. Set the project scope and success criteria

- [ ] Establish the primary deliverable of *price-category classification**. This was what the project was originally created for.
- [ ] Optional: Expand to **numeric nightly-price regression**. 
- [ ] Define explicitly what each model is for, what inputs will be available at prediction time, and whether predictions are city-specific or intended to transfer across cities.
- [ ] Specify the target precisely. For the existing four city-relative categories, document the 0.5×/1×/2× boundaries, currency/price cleaning, and how thresholds are fitted using training data only.
- [ ] Choose evaluation criteria beyond accuracy, including per-class precision/recall/F1 and a baseline that reflects class imbalance.

**Exit criteria:** Plan to design a short, unambiguous problem statement and a documented target/metric definition, all to be drafted into a full README.md file.

### 2. Make data acquisition and preprocessing reproducible

- [ ] Document all source links with appropriate copyright, when data was retrieved historically and currently, what files/variables expected, and other applicable data-use terms.
- [ ] Replace hard-coded relative paths and filename parsing assumptions with documented inputs and a repeatable load step; 
- [ ] Find a way to either validate the expected `state-city-AB-Listings date.csv` naming convention or replace the dependency on it.
- [ ] Validate required columns, parse prices and missing values consistently, and *report* dropped/invalid rows. The current cleaner drops missing prices but does not show validation or reporting for other required fields.
- [ ] Review features inferred from listing titles (bedrooms, bathrooms, shared baths, and the currently unused studio indicator); make parsing explicit, testable, and safe for missing or unexpected text.
- [ ] Decide which derived values are valid prediction-time features. In particular, document whether `actual minimum price` is an intended target or feature, and prevent any price-derived value from entering classification features.
- [ ] Store raw data outside version control by default; add an example/configuration pattern without checking in private or restricted datasets.

**Exit criteria:** a set of fully cleaned files for an end-user with clear validation errors and a summary of the resulting data and changes.

### 3. Establish leakage-safe, repeatable evaluation

- [ ] Remove target-derived columns from every feature set; verify feature columns are independent of labels.
- [ ] Split data reproducibly and appropriately for the goal (for example, stratified random splits for in-city classification or city-held-out splits for geographic generalization), and preserve row identity when exporting and aligning X/y data.
- [ ] Fit all learned preprocessing and category thresholds on training data only; apply the fitted transformations unchanged to validation/test data.
- [ ] Use a validation strategy for model and hyperparameter selection, keeping the final test set untouched until evaluation.
- [ ] Report per-class metrics, confusion matrices, and baseline comparisons
- [ ] Correct and test the old KNN metric implementation (false-positive/false-negative counts and accuracy denominator), then report per-class metrics, macro/weighted summaries, confusion matrices, and baseline comparisons on improved forms.
- [ ] Make similarity-matrix orientation and neighbor-to-label indexing explicit for both Euclidean and Cosine KNN; verify on a small fixture before running city-scale data.
- [ ] Record sample counts and split definitions with results; distinguish completed city evaluations from planned ones.

**Exit criteria:** a rerunnable evaluation report results file with appropriate test file and a stated generalization claim.

### 4. Build a maintainable modeling workflow

- [ ] Move reusable loading, feature preparation, training, and evaluation logic out of notebook cells into small Python modules.
- [ ] Add a dependency/environment manifest and document supported Python setup once the project structure is selected.
- [ ] Replace dense test-by-train distance/similarity matrices with memory-conscious implementations or chunked processing; the KNN notebook reports crashes at scale and the legacy cosine example samples data to work around them.
- [ ] Benchmark a simple, leakage-safe classifier against the majority baseline before tuning more complex models.
- [ ] Compare suitable scikit-learn baselines (KNN not from scratch) with similar preprocessing and splitting while retaining custom implementation.
- [ ] Complete and validate both custom KNN scoring paths,
- [ ] Add suitable scikit-learn baselines for comparison to from-scratch KNN and Naive Bayes implemtations. Make sure they also maintain consistent preprocessing and splits.
- [ ] If regression is selected as an additional pursued goal, establish a separate regression pipeline and suitable error metrics rather than reusing the classification target.

**Exit criteria:** a documented command or notebook workflow that is trainable and can evaluate selected models consistently without city-specific code duplication or avoidable memory failures.

### 5. Add quality checks and useful project documentation

- [ ] Add focused tests for price parsing, target thresholds, feature construction, split behavior, and metric calculation.
- [ ] Add a small synthetic or otherwise permitted fixture so core tests do not require downloading full datasets.
- [ ] Add linting/formatting and automated test execution in CI after the package structure is in place.
- [ ] Document data setup, training/evaluation commands, expected outputs, known limitations, and how to reproduce results.
- [ ] Replace notebook-only progress notes with concise plots/tables that explain what succeeded, what failed, and why.

**Exit criteria:** Ensure core checks run without external listing files.

### 6. Optional: package or serve predictions

- [ ] Define and validate prediction inputs; expose the same preprocessing used during training.
- [ ] Version model artifacts and record training-data dates and evaluation results if models are persisted.
- [ ] Add deployment, monitoring, and refresh procedures only if there is a concrete user and maintenance plan.

**Exit criteria:** an interface is added only after the underlying data and model workflow is reliable and its limitations are clearly communicated.

# Rice Experiment Agent

A small LangChain tool-calling agent (Gemini API) that answers questions about the results of my rice leaf disease study.

## Tools
- `get_results`: accuracy of all configurations for one training regime
- `best_model`: best configuration for one regime
- `compare`: accuracy difference between two configurations

## Example

**Question:** Compare the full model with the baseline under pooled training.

**Answer:**

Under the pooled training regime:

- Baseline (Configuration A): 47.8% accuracy
- Full model (Configuration E): 54.6% accuracy

The full model achieves an accuracy 6.8 percentage points higher than the baseline. However, because the test set contains only 59 images, this difference represents a small number of samples and should not be overstated.

## How to run
Open the notebook in Google Colab, run the cells and enter your own Gemini API key.

## Limitations
The results are hard-coded, and the underlying test set has only 59 images.

Built with AI assistance.

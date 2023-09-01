# Generate Tags

The "Generate Tags" page within Dataset Tools provides a streamlined method to harness the power of the WD 1.4 Auto Tagger for generating AI predictions of Booru tags for your image dataset. This feature significantly enriches the metadata of your dataset, making it more descriptive and searchable. It's crucial to be mindful of the threshold values as they directly impact the tag suggestions.

After tag generation, the list of tags is sorted based on model certainty before applying redundancy removal.

The feature includes a built-in algorithm for eliminating redundant tags. Please note that the redundancy removal feature prioritizes the first occurrence of a "redundant" tag, even if it may not be entirely accurate. For instance, the Auto Tagger model often generates tags such as **_"shirt, pants, white shirt, blue pants, blue hair, green hair"_** The redundancy removal process ensures that redundant tags are consolidated, resulting in cleaner and more concise tags like _**"white shirt, blue pants, blue hair"**_.

Furthermore, I've implemented several specialized cases in the redundancy removal feature, including:
- Hair Colors
- Hair Length
- Breasts Size
- Skin Colors
- Eyes Colors
- and a few other cases

I'm open to suggestions for additional cases! Feel free to recommend new categories to enhance the efficiency of the redundancy removal process further.

## Functionality

Using this page, you can:

- **Generate AI Predictions:** Automatically generate tags for your images using the WD 1.4 Auto Tagger.

## Configuration Options

When using the "Generate Tags" feature, you can customize the following options:

1. **Threshold Certainty for WD 1.4 Auto Tagger Predictions:** Adjust the certainty threshold for the Auto Tagger's predictions. Higher values produce more conservative tag suggestions, while lower values may capture a wider range of potential tags.

2. **Append Generated Tags to Already Existing File:** Choose whether to append the generated tags to an existing text file or create a new .txt file if one doesn't already exist.

3. **Create Weighted Captions (Not Recommended):** This option is not recommended for general use. It's designed for specialized cases, and if you're unsure of its purpose, it's best to leave it unchecked.

## Usage

1. **Select Input and Output Folders:** Specify the input folder containing your images and the output folder where the generated tags will be saved.

2. **Configure Settings:** Adjust the configuration options based on your dataset type and size. Recommended starting settings are pre-configured for your convenience.

3. **Generate Tags:** Click the "Generate" button to initiate the tag generation process.

## Tips

- Experiment with different threshold values to find the right balance between tag coverage and avoiding false positives.
- For anime and smaller datasets, a threshold around 0.35 is usually a good starting point.
- For photographs, consider lower values like 0.20 or 0.25, but beware of potential false positives.
- For larger datasets (300+ images), higher threshold values (e.g., 0.5-0.6) may help reduce false positives.
- _Its usually better to have missing tags instead of having wrong or misleading ones; having wrong tags could mean that your model needs to be trained for longer_.

## Example

![GenerateTagsPage](https://github.com/Particle1904/DatasetHelpers/assets/6633799/3d88939d-c514-413e-8a68-1f1a748f7747)

The "Generate Tags" feature is a valuable tool for enriching your dataset with relevant tags, but remember to review and refine generated tags to ensure accuracy and consistency.

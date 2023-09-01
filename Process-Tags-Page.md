# Process Tags

The "Process Tags" page within Dataset Tools empowers you to perform bulk processing of `.txt` files, applying a range of optional features to enhance your dataset's metadata management. This feature enables you to make modifications to tags efficiently, ensuring consistency and relevance.

## Functionality

Using this page, you can:

- **Add Tags to All .txt Files:** Add one or multiple tags to all `.txt` files in your dataset.

- **Emphasize Tags:** Bring one or multiple tags to the front of the list of tags in all `.txt` files, emphasizing their importance.

- **Remove Tags:** Remove one or multiple tags from all `.txt` files to streamline your dataset's tags. 

- **Replace Tags:** Replace one or multiple tags with a list of the same size in all `.txt` files. For example, change "tag1, tag2" to "newTag1, newTag2." Ensure that the number of tags to be replaced and the replacement tags match.

- **Randomize Tags:** Shuffle the order of tags within `.txt` files for added variety and diversity in your dataset. This feature is present in most training scripts and programs; it does it while training.

- **Rename Image Files:** Rename all image files and their corresponding `.txt` and `.caption` files (if present) in ascending order, simplifying dataset organization.

- **Apply Redundancy Removal:** Implement redundancy removal for `.txt` files, eliminating duplicate tags as discussed in the Generate Tags page.
   - Please note that the redundancy removal feature prioritizes the first occurrence of a "redundant" tag, even if it may not be entirely accurate. For instance, the Auto Tagger model often generates tags such as "shirt, pants, white shirt, blue pants, blue hair, green hair" The redundancy removal process ensures that redundant tags are consolidated, resulting in cleaner and more concise tags like "white shirt, blue pants, blue hair".
   - Furthermore, I've implemented several specialized cases in the redundancy removal feature, including:
      - Hair Colors
      - Hair Length
      - Breasts Size
      - Skin Colors
      - Eyes Colors
      - and a few other cases
      - I'm open to suggestions for additional cases! Feel free to recommend new categories to enhance the efficiency of the redundancy removal process further.

- **Calculate Tag Frequency:** Calculate the frequency of each tag present in the dataset and display it in the GUI, facilitating the identification of underused tags that could be removed.

## Usage

1. **Select Input and Output Folders:** Specify the input folder containing your `.txt` files and the output folder where the processed files will be saved.

2. **Choose Desired Processing Options:** Select one or more of the processing options mentioned above to customize how you want your tags and dataset to be handled.

3. **Execute Processing:** Click the "Process" button to initiate the bulk processing of `.txt` files with the chosen options.

## Example

![ProcessTags](https://github.com/Particle1904/DatasetHelpers/assets/6633799/29fa3dc0-933b-4b77-b87f-24c736ab5b56)

The "Process Tags" feature offers an array of tools for efficiently managing and enhancing your dataset's metadata, ensuring it remains up-to-date and aligned with your project's goals.

## Tips

- Utilize the various processing options to optimize and refine the tags within your dataset.
- Regularly review tag frequencies to maintain tag relevance and dataset quality.
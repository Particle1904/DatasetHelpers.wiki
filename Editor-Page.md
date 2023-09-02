# Tags/Captions Editor

The "Tags/Captions Editor" is a powerful tool within Dataset Tools that allows you to manage and edit tags and captions efficiently. This feature is designed to streamline the process of reviewing and modifying metadata associated with your images.

## Functionality

The "Tags/Captions Editor" offers a wide range of features to enhance your metadata editing experience:

1. **Side-by-Side View:** View the image alongside its `.caption` and `.txt` files, with the ability to blur and unblur the current image (inside the editor) by clicking on it.

2. **Advanced Search Configuration:** Filter images using a buildable search configuration that includes searching for specific tags, excluding tags by prepending "!" to a tag and using the "AND" operator to find images containing multiple tags.

   - Example Search Configuration: "tag1, tag2, !tag3, tag4 AND tag5."

3. **Random Image Selection:** Retrieve a random image from the selected dataset, making it useful for testing random prompts after training a model.

4. **Switch Between .txt and .caption Files:** Seamlessly switch between editing `.txt` and `.caption` files, supporting both file extensions.

5. **Copy to Clipboard:** Copy the entire `.caption` or `.txt` from the current selected image to the OS clipboard for quick use.

6. **Auto-Save Editor:** Edit and automatically save changes to the current selected image's `.txt` or `.caption` file.

7. **Efficient Navigation:** Navigate large datasets effortlessly with intuitive keyboard and mouse shortcuts on the Editor page:

   - Press F1 or Mouse Button 4 to move back one image.
   - Press F2 or Mouse Button 5 to advance one image.
   - Use F3 to step back by 10 images and F4 to skip forward by 10.
   - For larger leaps, press F5 to rewind by 100 images and F6 to fast-forward by 100.
   - Instantly switch between blurred and normal versions of the current image using F8 or Mouse Button 3 (mouse wheel click).

8. **Highlight Specified Tags:** Highlight specified tags/words in the current selected image to easily see if the term its present or not, making it easier to iterate on the dataset.

## Usage

1. **Select Input Dataset:** Choose the dataset you want to edit within the "Tags/Captions Editor."

2. **Optionally Configure Search Filters:** Use the advanced search configuration to filter images based on specific tags and criteria.

3. **Edit Tags and Captions:** Make changes to tags and captions directly within the editor, with auto-saving functionality.

4. **Navigate Efficiently:** Utilize keyboard and mouse shortcuts to navigate through your dataset seamlessly.

5. **Toggle Image Blurring:** Quickly toggle image blurring on and off for better visibility.

6. **Copy to Clipboard:** Easily copy entire `.caption` or `.txt` contents to your clipboard for external use.

## Example

![EditorPage](https://github.com/Particle1904/DatasetHelpers/assets/6633799/f2b6a241-277b-4cdf-83b8-6173b2040a9f)

The "Tags/Captions Editor" is an invaluable tool for managing and enhancing your dataset's metadata, making it easier to review, edit, and organize your image files and their associated captions and tags.

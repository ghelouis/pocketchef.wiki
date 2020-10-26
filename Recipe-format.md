Below are some details about the format used for exporting/importing a recipe. It was designed to be as simple as possible and most importantly human readable/editable. It is entirely possible to write down a recipe using an external tool and import it in Pocket Chef.

**If the recipe has no images**, it gets represented a single .md file. It is a simple text file using basic markdown.

Example:

Content of Cookies.md:
```
# Cookies

For 4 people
## Ingredients
- Some of this
- More of that

## Instructions
- First do this
- Then do that

## Utensils
- 1 spoon

## Notes
Enjoy this delicious food!
```

All sections are optional apart from the first line (the title).

**If the recipe has images**, the recipe is exported as a zip archive (.zip file).

Example:

```
Cookies.zip
  |-- Cookies.md
  |-- images
        |-- some_image.jpg
        |-- another_image.jpg
        |-- ...
```

If creating the zip manually, make sure it doesn't contain a root folder.
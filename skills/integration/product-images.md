# Matching images to colors

`GET /v1.1.0/suppliers/{code}/medias/{product_id}?media_type=Image` returns a product's images. Suppliers link them to variants in different ways:

- by part: each image has a `partId`, often repeated for every size;
- by color: `color` is filled in, with one set of images for all the sizes;
- by product only: `partId` and `color` are empty, so nothing says which color an image shows.

## Order to try

For a variant with a `partId` and a color:

1. Images with the same `partId`.
2. Images whose `color` matches, ignoring capitals. Compare it with the part's `colorName` in `ColorArray.Color[]`, then with `standardColorName`.
3. Images of the product: no `partId`, or one equal to the product ID.

At step 3 the image may show another color. Label it as the product's image, not the variant's.

## Choosing among several

- `ClassTypeArray.ClassType[].classTypeId` says what an image shows: `1006` primary, `1001` blank, `1007` front, `1002` decorated. Use primary or blank for a product page. A decorated image shows somebody's logo.
- Prefer the larger image when `width` and `height` are there. They're often null.
- Skip files a browser can't show, such as `.psd` and `.pdf`.
- Copy the images instead of linking to the supplier's server, if the user's agreement with the supplier allows it. The links change.

In Python, `MediaContentService` in the public package [psdomain](https://github.com/GallardoSolutions/psdomain/blob/main/src/psdomain/services/media_content.py) has filters by part, color and product.

# Breedbase Developer's Guide: Images

## Image storage description

Breedbase has an embedded system for dealing with all images that are being stored with different object types. Image files in Breedbase are stored in the filesystem, with metadata about the image being stored in the database, in the table `metadata.md_image`. Files are stored in the directory in the config variable `image_path` (accessible with `$c->config->{image_path}`) and are available at the url at given by the config variable `image_dir`.

The image object `CXGN::Image` in the `sgn` repo handles all the image related activities, such as storing a new image, retrieving and image, and changing image metadata.

The image import (using the `process_image` function in `CXGN::Image`) generates 4 image sizes (thumbnail, small, medium and large, in addition to the original file) and stores the image in the file system at the image path, at a subdirectory that is given by the md5 checksum of the original image, and generating 4 nested directories from the first 4 pairs of characters, and a subdirectory from the rest of the 24 characters. The md5 checksum is stored in the database in the `md5sum` field of `metadata.md_image` table.

The database image object can be linked to various other data objects in the database through linking tables, such as to stocks (`phenome.stock_image`), organisms (`metadata.md_image_organism`), cvterms (`metadata.md_image_cvterm`), or tags (`metadata.md_image_tags`). 




## Image upload - user interface


## Image upload - backend scripts


## Image upload using the Fieldbook app
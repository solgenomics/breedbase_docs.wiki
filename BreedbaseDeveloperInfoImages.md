# Breedbase Developer's Guide: Images

## Image storage description

Breedbase has an embedded system for dealing with all images that are being stored with different object types. Image files in Breedbase are stored in the filesystem, with metadata about the image being stored in the database, in the table `metadata.md_image`. Files are stored in the directory in the config variable `image_path` (accessible with `$c->config->{image_path}`) and are available at the url at given by the config variable `image_dir`.

The image object `CXGN::Image` in the `sgn` repo handles all the image related activities, such as storing a new image, retrieving and image, and changing image metadata.




## Image upload - user interface


## Image upload - backend scripts


## Image upload using the Fieldbook app
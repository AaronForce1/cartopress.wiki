#Using an Existing CartoDB Table

It is recommended to start with a clean slate when using CartoPress, but if you know what you are doing, it is possible to use an existing table. The main reason you would want to use and existing table is if you have a table that already contains geo data that you would like to use — especially if you have a lot of posts.

You can easily use an existing table by uploading the dataset to CartoDB. In the CartoPress settings you should use this dataset name as the table name. When click the **'Connect to CartoDB'** button you will be asked to confirm that you would like to use an existing table. If you click **'OK'**, CartoPress will ensure the following columns exist in the dataset:

* name = cp_post_id, column type = integer, corresponds to the WP Post ID
* name = cp_post_title, column type = text, corresponds to the WP Post Title
* name = cp_post_content, column type = text, corresponds to the WP Post Content
* name = cp_post_description, column type = text, corresponds to the Summary Description
* name = cp_post_date, column type = date, corresponds to the WP Post Date
* name = cp_post_type, column type = text, corresponds to the WP Post Type (post, page, attachment)
* name = cp_post_permalink, column type = text, corresponds to the WP Post Permalink
* name = cp_post_categories, column type = text, corresponds to a comma separated list of categories
* name = cp_post_tags, column type = text, corresponds to a comma separated list of tags
* name = cp_post_featuredimage_url, column type = text, corresponds to the URL for the WP Post Featured Image
* name = cp_post_format, column type = text, corresponds to the WP Post Format
* name = cp_post_author, column type = text, corresponds to the WP Post Author
* name = cp_geo_streetnumber, column type = text, corresponds to the geo field address number
* name = cp_geo_street, column type = text, corresponds to the geo field street
* name = cp_geo_adminlevel4_vill_neigh, column type = text, corresponds to the geo field village/neighborhood
* name = cp_geo_adminlevel3_city, column type = text, corresponds to the geo field city
* name = cp_geo_adminlevel2_county, column type = text, corresponds to the geo field county
* name = cp_geo_adminlevel1_st_prov_region, column type = text, corresponds to the geo field state/region
* name = cp_geo_adminlevel0_country, column type = text, corresponds to the geo field country
* name = cp_geo_postal, column type = text, corresponds to the geo field post code
* name = cp_geo_lat, column type = float, corresponds to the geo field latitude
* name = cp_geo_long, column type = float, corresponds to the geo field long
* name = cp_geo_displayname, column type = text, corresponds to the geo field display name

If any of these columns are not already present in the existing dataset they will be created automatically. You should be sure to rename any columns containing the corresponding data exactly to the CartoPress pre-defined name or else a new column will be created with that name instead.

####Post ID
The WordPress Post ID, located in the **'cp_post_id column'**, is the joining attribute between CartoDB and WordPress. If you want your existing dataset to sync appropriately, your dataset should have this column present.

####CartoDB Generated Columns
Also note that CartoDB will also automatically add the **'cartodb_id'** and **'the_geom'** columns to your dataset. The 'cartodb_id' is the unique id for the CartoDB dataset. This does not correspond to the 'cp_post_id' column, though both are unique IDs.

The column the_geom' is a special data type call _geometry_ which is used to actually generate the points on the map. When you import your dataset to CartoDB, assuming that you have lat/long data already in their own columns, CartoDB can generate the_geom column using it's built-in georeference tool. See the CartoDB documentation for more information.
#Using an Existing CartoDB Table

* [CartoPress-ified Column Names](#col_names)
* [Post ID](#post_id)
* [CartoDB Generated Columns](#generated_cols)
* [Bulk Action Tools](#bulk_actions)

It is recommended to start with a clean slate when using CartoPress, but if you know what you are doing, it is possible to use an existing table. The main reason you would want to use and existing table is if you have a table that already contains geo data that you would like to use — especially if you have a lot of posts.

#### <a name="col_names"></a>CartoPress-ified Column Names
You can easily use an existing table by uploading the dataset to CartoDB. In the CartoPress settings you should use this dataset name as the table name. When you click the **'Connect to CartoDB'** button you will be asked to confirm that you would like to use an existing table. If you click **'OK'**, CartoPress will ensure the following columns exist in the dataset:

* name = _cp_post_id_, column type = _integer_, corresponds to the WP Post ID
* name = _cp_post_title_, column type = _text_, corresponds to the WP Post Title
* name = _cp_post_content_, column type = _text_, corresponds to the WP Post Content
* name = _cp_post_description_, column type = _text_, corresponds to the Summary Description
* name = _cp_post_date_, column type = date, corresponds to the WP Post Date
* name = _cp_post_type_, column type = _text_, corresponds to the WP Post Type (post, page, attachment)
* name = _cp_post_permalink_, column type = _text_, corresponds to the WP Post Permalink
* name = _cp_post_categories_, column type = _text_, corresponds to a comma separated list of categories
* name = _cp_post_tags_, column type = _text_, corresponds to a comma separated list of tags
* name = _cp_post_featuredimage_url_, column type = _text_, corresponds to the URL for the WP Post Featured Image
* name = _cp_post_format_, column type = _text_, corresponds to the WP Post Format
* name = _cp_post_author_, column type = _text_, corresponds to the WP Post Author
* name = _cp_geo_streetnumber_, column type = _text_, corresponds to the geo field address number
* name = _cp_geo_street_, column type = _text_, corresponds to the geo field street
* name = _cp_geo_adminlevel4_vill_neigh_, column type = _text_, corresponds to the geo field village/neighborhood
* name = _cp_geo_adminlevel3_city_, column type = _text_, corresponds to the geo field city
* name = _cp_geo_adminlevel2_county_, column type = _text_, corresponds to the geo field county
* name = _cp_geo_adminlevel1_st_prov_region_, column type = _text_, corresponds to the geo field state/region
* name = _cp_geo_adminlevel0_country_, column type = _text_, corresponds to the geo field country
* name = _cp_geo_postal_, column type = _text_, corresponds to the geo field post code
* name = _cp_geo_lat_, column type = _float_, corresponds to the geo field latitude
* name = _cp_geo_long_, column type = _float_, corresponds to the geo field long
* name = _cp_geo_displayname_, column type = _text_, corresponds to the geo field display name

If any of these columns are not already present in the existing dataset they will be created automatically. You should be sure to rename any columns containing the corresponding data exactly to the CartoPress pre-defined name or else a new column will be created with that name instead.

--
See also [cartopress_cartopressify_table](http://hallisey.github.io/cartopress/documentation/classes/cartopress_sync.html#method_cartopress_cartopressify_table) in the PHP API generated documentation

#### <a name="post_id"></a>Post ID
The WordPress Post ID, located in the **'cp_post_id'** column, is the joining attribute between CartoDB and WordPress. If you want your existing dataset to sync appropriately, your dataset should have this column present.

#### <a name="generated_cols"></a>CartoDB Generated Columns
Also note that CartoDB will also automatically add the **'cartodb_id'** and **'the_geom'** columns to your dataset. The 'cartodb_id' is the unique id for the CartoDB dataset. This does not correspond to the 'cp_post_id' column, though both are unique IDs.

The column the_geom' is a special data type call _geometry_ which is used to actually generate the points on the map. When you import your dataset to CartoDB, assuming that you have lat/long data already in their own columns, CartoDB can generate the_geom column using it's built-in georeference tool. See the [CartoDB documentation](http://docs.cartodb.com/) for more information.

#### <a name="bulk_actions"></a>Bulk Action Tools
CartoPress installs custom Bulk Actions for Deleting and Restoring to CartoDB. The **'Restore to CartoDB'** action can be used for syncing posts to CartoDB. Assuming that you have an existing dataset containing at least the Post ID and lat/long data, it should be possible to sync other core WordPress data to CartoDB using the Restore tool.
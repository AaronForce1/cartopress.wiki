### Using the CartoPress Geolocator

* [Choosing a Location](#chose_location)
* [Adding a Summary Description](#summary)
* [Manually Inputting Geo Data](#manual_edit)
* [Saving and Publishing](#saving)
* [Geolocator Settings Panel](#geolocator_settings)

The CartoPress Geolocator will appear on the Post Edit screens for each post type checked in the CartoPress settings. The geolocator allows you to input and save location data for each post. The geolocator contains the omnibar for searching, a preview map, a settings panel, and the geo fields. See the screenshot below.

[[images/geolocator.png|alt=Geolocator]]

#### <a name="chose_location"></a>Choosing a Location
If you would like to sync a post to CartoDB, you must supply the location information. Only the latitude and longitude are required for syncing to CartoDB. As long as those fields are inputted in the geo fields, the rest can remain blank if you prefer.

**Using the Omnibar:** The easiest way to get a location is to type an address into the omnibar and click **'Search'**. The top ten locations matching your search query will populate in the search results sidebar.

[[images/search.png|alt=Search]]

You can select one of the location results and the geo data will automatically populate itself in the geo fields. Clicking on the **'X'** to the left of the "Search Results" text will hide the search results sidebar. You can toggle the sidebar by additionally clicking on the **'+'** button that appears in the top right corner of the map when the sidebar is collapsed.

The geo fields that are auto-populated by the search result will be highlighted with a blue outline to let you know which fields were populated.

[[images/results-highlighted.png|alt=Auto-Populated Fields]]

**Using your Current Location:** Alternatively, you use your current location by clicking on the current location button. Your browser will give a prompt asking if it is okay to share your location, and upon confirmation, the latitude and longitude will populate with your current location. The text "Current Location" will appear in the Display Name Field.

----
#### <a name="summary"></a>Adding a Summary Description
CartoPress comes with a built-in meta field for inputting a custom summary description. This is intended to be an optional field for adding an extra description. However, if you would prefer to you the existing Post Excerpt, just leave the summary description blank and the excerpt will sync in its place. If both the summary description field and the post excerpt fields are blanks, a summary will be created by using the first 55 words for the Post Content.

[[images/summary.png|alt=Summary Description]]

----
#### <a name="manual_edit"></a>Manually Inputting Geo Data
You can easily input or manually edit search result data by enabling geo data editing. To do this, simply toggle the **'Allow Geo Data Editing' button located underneath the preview map. The geo fields will unlock and the background will change to white.

[[images/manual-edit.png|alt=Enable Geo Data Editing]]

----
#### <a name="saving"></a>Saving and Publishing
Geo data will automatically save for the post when you save the post by clicking on the **'Update'** button (or Publish if it is a new post). As long as the post status is set to _'Publish'_, and the latitude and longitude are set, the information should sync with CartoDB. When the post is finished saving, the **'CartoDB ID'** will appear next to the settings panel toggle.

[[images/cartodb_id.png|alt=CartoDB ID]]

In addition, an admin notice will appear at the bottom of the geolocator.

[[images/admin-notice1.png|alt=Admin Notice Success]]

The post will then appear as a row in your CartoDB table.

[[images/cartodb_table.png|alt=CartoDB Table]]

----
#### <a name="geolocator_settings"></a>Geolocator Settings Panel
The settings panel provides some additional options for handling geo data. You can access the panel by clicking on the toggle to the bottom right of the preview map, next to the CartoDB ID. Use the panel to:
* Optionally choose **'Do Not Sync'** on a single post basis
* **'Delete Geo Data'** will remove all geo data from both the WordPress database and CartoDB.
* **'Revert to Saved Data'** will reset to the geo fields to the data that is saved in the WordPress database.

[[images/settingspanel.png|alt=Geolocator Settings Panel]] 

Since CartoPress pulls the geo field data from CartoDB after it is synced to CartoDB, it is possible to edit the geo data in CartoDB and have it sync back into WordPress. The Revert button is useful for resetting the data back to the WordPress data in case you change your mind.

_Note: Only the geo data can be edited in CartoDB and synced back with WordPress. Any changes made to WordPress core data such as Post Content, Title, etc. in CartoDB, directly, will be lost the next time the post is updated from WordPress (unless of course you also make the change in WordPress)._

----
Next Topic:

[Using the Custom Bulk Actions](Using-the-Custom-Bulk-Actions)

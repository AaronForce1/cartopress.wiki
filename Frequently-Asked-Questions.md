###FAQs
* [How do I create a CartoDB account?](#faq1)
* [How do I geocode my posts?](#faq2)
* [How do I manually input geo data?](#faq3)
* [What is the mapping engine used by the Geocoder?](#faq4)
* [Do drafts and private posts sync to CartoDB?](#faq5)
* [Can I choose to not sync a single post on a case-by-case basis?](#faq6)
* [How can I remove geodata from CartoDB, but keep my post published?](#faq7)
* [Can I write a custom summary description for my infowindows?](#faq8)
* [Why are there no custom fields appearing in the Select menu even though I have the Custom Fields box checked in the sync settings?](#faq9)
* [Will CartoPress automatically geocode my existing Published posts?](#faq10)
* [Can I use an existing CartoDB dataset?](#faq11)
* [How do I actually make a map?](#faq12)
* [How do I embed a map on my site?](#faq13)

----
#### <a name="faq1"><a/>How do I create a CartoDB account?

You can create a free CartoDB account by visiting [https://cartodb.com/signup](https://cartodb.com/signup).

----
#### <a name="faq2"><a/>How do I geocode my posts?

The CartoPress Geocoder will appear on the edit screens for the post types that are checked in the settings. The easiest way to geocode is to input an address into the Search field and select one of the results. Note that not all of the geo-fields are required for syncing to CartoDB. At a minimum, only the latitude and longitude fields are required in order for the sync to work. A CartoDB ID will appear to the bottom-right of preview map when a post has been successfully synced to CartoDB.

--
See Also: [Using the CartoPress Geolocator](Using-the-CartoPress-Geolocator)

----
#### <a name="faq3"><a/>How do I manually input geo data?

Checking the "Allow Geo Data Editing" box will unlock the geo fields for editing. This is useful for changing the Display Name or manually filling in fields that the Search does not. You can also manually edit the latitude and longitude fields.

----
#### <a name="faq4"><a/>What is the mapping engine used by the Geocoder?

The Geocoder search feature uses [Nominatim](http://wiki.openstreetmap.org/wiki/Nominatim), OpenStreetMap's open source georeferencer. Please note that the results produced from the Nominatim query are not required to geocode your posts, but simply provides an easy way to obtain the required latitude and longitude information. You can also manually input this data.

----
#### <a name="faq5"><a/>Do drafts and private posts sync to CartoDB?

No, only posts with the status of 'Publish' will be synced. If you later change a published post to private, trash, draft or any other type, it will automatically be deleted from your CartoDB dataset.

----
#### <a name="faq6"><a/>Can I choose to not sync a single post on a case-by-case basis?

Yes, you can click the 'Do Not Sync' toggle to optionally choose to not sync a published post. You can find this by clicking on the Geocoder settings tool just to the right of the CartoDB ID in the Geocoder. Note that it is only necessary to use this button if you would like to keep geodata stored for the post, but not sync with CartoDB. Any post that does not contain latitude and longitude data will not sync anyway.

----
#### <a name="faq7"><a/>How can I remove geodata from CartoDB, but keep my post published?

The Geocoder settings toggle (located to the right of the CartoDB ID) contains a 'Delete Geo Data' button. Click this button remove all geodata from both CartoDB and geodata stored directly in the WordPress database. If you would like to prevent the post from re-syncing to CartoDB, either leave the latitude and longitude fields blank or use the 'Do Not Sync' button.

----
#### <a name="faq8"><a/>Can I write a custom summary description for my infowindows?

Yes, use the Summary Description textarea to write your own custom summary description. Alternatively, if you are using Post Excerpt, you can leave the Summary Description blank and the Post Exceprt will be used instead. If both the Post Excerpt and Summary Description are blank, a summary will be generated using the first 55 words of the Post Content.

----
#### <a name="faq9"><a/>Why are there no custom fields appearing in the Select menu even though I have the Custom Fields box checked in the sync settings?

You must have at least one custom field in use. Any custom field meta keys that are currently set will appear in the select menu.

--
See Also: [Using Custom Fields](Using-Custom-Fields)

----
#### <a name="faq10"><a/>Will CartoPress automatically geocode my existing Published posts?

Unfortunately no, CartoPress will only sync data that is added or edited after the plugin has been installed. You will have to manually enter at least latitude and longitude data for each of the existing posts in order to sync. If you have a lot of posta and geodata saved in a custom field or from another plugin, there may be some creative work-arounds for bulk syncing, but this would need to be taken on a case-by-case basis.

----
#### <a name="faq11"><a/>Can I use an existing CartoDB dataset?

Yes, though it is recommended to start fresh. You can input an existing tablename in the CartoPress Settings, and you will get a prompt asking you to confirm the use of an existing dataset. Note that CartoPress uses a standard set of column names in order to sync to CartoDB and by confirming the use of an existing table, CartoPress will add these standardized columns to your table if they do not already exist. If you plan to use an existing table, you should make sure that your column names match exactly the column names used by CartoPress. Please see the [documentation](Using-an-Existing-CartoDB-Table) for a listing of these names. 

Also note that the WordPress Post ID is the joining attribute that allows syncing to occur. If your existing dataset does not have a column of Post IDs, then it is more than likely better to use a new dataset from scratch instead.

--
See Also: [Using the an Exising CartoDB Table](Using-an-Existing-CartoDB-Table)

----
#### <a name="faq12"><a/>How do I actually make a map?

CartoPress is a tool for linking your WordPress data to CartoDB. Therefore, CartoPress does not contain any publishing settings, and all map-making must be done with CartoDB. But no worries, its super easy. Just login to your CartoDB account, select your dataset. You should see all of your data in a table view. Click on the Map view and you will instantly see a simple visualization of your data. You can customize this by using the Wizards, CartoCSS, SQL, Infowindow settings in the panel to the right. You can also use this same panel to add additional layers. When you are ready, you can click the "Visualize" button to create the map, where you can continue to use the editor to added labels, change the basemap, and Publish your map.

----
#### <a name="faq13"><a/>How do I embed a map on my site?

The easiest way to do this is to use the 'embed' option in the CartoDB publishing options. This will automatically generate the code to insert the map into a post or a blank page on your site. You can share the map directly by using the 'share' publishing option. You can also get a little a crazy and use the CartoDB.js API to create awesome custom visualizations and applications with your data.

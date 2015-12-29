###Using Custom Fields
You can sync your own custom data to CartoDB by using Custom Fields. On the CartoPress **Settings** page be sure to check the **Custom Fields** box under the **Data Sync Options**. The settings will automatically expand to include additional custom field settings.

[[images/customfields-none.png|alt=Custom Fields without fields]]

All available custom fields will appear in the select menu. If there are none available, you must first create at least one custom field by adding it to a post on the **'Post Edit'** screen. See the image below:

[[images/customfields.png|alt=Custom Fields]]

Once you have at least one custom field in use, it will appear in the drop-down select menu.

[[images/customfields-withfields.png|alt=Custom Fields with fields]]

Select the custom field that you would like to sync and click the **'Add Custom Field'** button. A column will automatically be added to your CartoDB dataset. Custom Field column name will always follow the following format: _'cp_post_customfield_{{custom_field_name}}'_. A table will appear below the custom field drop-down menu that will show which custom fields have been added to CartoDB and syncing.

[[images/customfields-applied.png|alt=Custom Fields with fields]]

From this table you can uncheck the box to optionally stop syncing for that field, or you can click the **'Remove'** button which will stop syncing and remove the column from CartoDB. _Note: If you use the 'Remove' button all data from CartoDB will removed. Make sure to backup your CartoDB dataset before removing data in case you want it later._

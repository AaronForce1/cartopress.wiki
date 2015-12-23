#Using the Custom Bulk Actions

CartoPress installs two custom Bulk Actions to the Post and Page List Table: **'Delete from CartoDB'** and **'Restore to CartoDB'**. 

[[images/bulk-actions.png|alt=Bulk Actions]]

'Delete from CartoDB' allows you to delete the rows from CartoDB that correspond to the selected Posts in the List Table.

'Restore to CartoDB' allows you to restore posts to CartoDB.

Neither of these actions have any impact on the data stored in the WordPress database and only effect CartoDB. Additionally, even though geo data will be deleted from CartoDB, it will not delete the geo data stored in wp_postmeta.
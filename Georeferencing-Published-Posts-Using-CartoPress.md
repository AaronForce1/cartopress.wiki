#Georeferencing Published Posts Using CartoPress

If you have a large site and want to start using CartoPress, it can be a daunting task to manually add geodata to each of your existing published posts using the CartoPress Geolocator. It can be very time consuming to open each of your published posts, inputting geodata into CartoPress and save each post. This is the main reason you might want to [use an existing table in CartoDB](Using-an-Existing-CartoDB-Table) instead of starting from a clean slate – especially if you already have spent time geotagging your posts with an address or lat/long infomation, either in a custom field, or by using another plugin.

**This tutorial is meant to function as a general guide and not a step-by-step approach.** As everyone’s site is different, some manual work will inevitably need to be done to format your data the way it needs to be. The process outlined in this guide will likely need to be modified to suit your own purpose.

----

#####Outline
* [Step 1: Obtain a CSV file of your WordPress site](#step1)
* [Step 2: Use Excel or another spreadsheet tool to edit the CSV to remove unnecessary data](#step2)
* [Step 3: Setup the geo fields](#step3)
* [Step 4: Rename the column names](#step4)
* [Step 5: Georeference the addresses](#step5)
* [Step 6: Import your CSV to CartoDB](#step6)
* [Step 7: Connect to CartoDB using CartoPress](#step7)
* [Step 8: Running the Bulk Actions](#step8)

----

#### <a name="step1"></a>Step 1: Obtain a CSV file of your WordPress site
CartoPress requires latitude and longitude data in order for posts to sync to CartoDB. In addition, the Post ID for the WordPress post is used to link the two databases together. So, at the bare minimum, your existing table should have a column for the Post ID and a column for the geotagged address or separate columns for latitude and longitude. The CSV file will be used to isolate this data. There are several plugins that allow you to download a CSV of your WordPress data. This example will use [WP CSV](https://wordpress.org/plugins/wp-csv/) to make a CSV of the example site. This plugin should give you all of the fields that you need, but try with another plugin if it doesn’t.

In order to download a CSV using WP CSV, go to **WP CSV > Export** and press the **'Export'** button. When the status bar reaches 100%, click the **'Download'** link.

[[images/tutorial1.png]]

---

#### <a name="step2"></a>Step 2: Use Excel or another spreadsheet tool to edit the CSV to remove unnecessary data
Open the CSV file that you just downloaded. The CSV will include posts types and posts statuses in your database. Since CartoPress will only sync _‘Published’_ posts, we need to delete all rows that do not have _‘Publish’_ as the Post Status. For this example, I am only interested in the _‘Post’_ Post Type as well, so I will also remove all rows that do not have the ‘Post’ post type. Using Excel, you can easily sort the CSV by header label to make it easy to isolate published posts.

You can also remove all of the columns except for the Post ID column (wp_ID) and the column(s) that contain your address information or other geoata. You can optionally choose to save whatever columns that you choose, but keep in mind that CartoPress can automatically sync Post Title, Post Content, Permalink, Categories, Date, Tags, Author, Featured Image URL, and Post Format, so it is not necessary to save those. If you have geodata saved in a custom field, you can find it in a column that starts with **‘cf_’**, or **‘cf__’** (two underscores) if another plugin has saved it to a hidden custom field.

[[images/tutorial2.png]]

--- 

#### <a name="step3"></a>Step 3: Setup the geo fields
In the example site, I happen to have geodata all over the place. 90% of the posts contain geo information in the Post Title and follow a pattern: "I'm From {{Location}}". So I will duplicate the Post Title column, renaming it **‘Location’**, sort it alphabetically, and use the Find and Replace tool in Excel to ensure that only address information is present in the column by removing the rest of the string. The rest of the posts have geodata in either a tag, an associated URL located in a custom field, or directly in the Post Content. I also saved those columns so I can manually input the addresses into the Location column. See the screenshots below:

[[images/tutorial3.png]]

[[images/tutorial4.png]]

If you have address information saved in separate fields, that is okay too. Just follow the next step to make sure the column names are named appropriately.

---

#### <a name="step4"></a>Step 4: Rename the column names
Now that I have a column with the address information, I am going to go ahead and delete the rest of the columns except for the Post ID and my single address column.

[[images/tutorial5.png]]

If you have your address information in multiple columns (or even better, latitude and longitude in separate columns), you should rename the columns to the CartoPress standard column names. So, for example, if you have latitude and longitude columns, you should rename thems **'cp_geo_lat'** and **'cp_geo_long'** respectively. If you have a column that you would like to you use for the Display Name or separate columns for City, State, Country, Postal Code, Street, etc. you should rename those columns to their respective CartoPress names. See the [CartoPress-ified Column Names section in Using an Existing CartoDB Table](Using-an-Existing-CartoDB-Table#col_names) as a reference for the standard column names.
 
If you have latitude and longitude columns, you’re already ahead of the game and can skip ahead to [Step 6](#step6). If you only have address information like me, you will have to follow Step 5 to georeference the address information to get the latitude and longitude.

---

#### <a name="step5"></a>Step 5: Georeference the addresses
There multiple methods for georeferencing your address column(s). The easiest way is to upload your CSV to CartoDB. Using the built-in georeference tool, you can select which columns contain your address information. There are a few drawbacks from using the CartoDB georeferencer: 
1) CartoDB places limits on how much georeferencing you can do in a month for free accounts  
2) CartoDB will place the lat/long data in “the_geom” column and additional work will need to be done to separate into separate lat/long fields  
3) If you want to also sync the other geo fields, you will have to manually input them if you don't already have them

Since CartoPress uses [Nominatim](http://nominatim.openstreetmap.org/) as its georeferencing engine in the Geolocator, I wrote a Python script that uses the same API to search each address and then parse the result into separate columns. I first used an online tool to covert my CSV data to JSON format to make it easier to handle in my script. The example script below parses the location information from my Location column into CSV friendly rows. Instead of outputting a new CSV I simply printed to the console and copied into a new text file, but you could modify this script to output a CSV if you wish.

    #import the required modules
    import exceptions
    import json, requests

    #source json
    urlData = "ifd.json"
    #main harvest
    def parse_json(urlData):
        #open the json
        with open(urlData) as data:
            # Use the json module to load the string data into a dictionary
            json_data = json.load(data)
        
            #defining the main level variables
            for i in json_data:
                id = i["cp_post_id"]
                location = i["location"]
                 
                #define the API URL
                osm_query = "http://nominatim.openstreetmap.org/search?q="+location+"&addressdetails=1&format=json" 
                # Open the URL and read the data
                r = requests.get(osm_query, headers={'Accept-Language': 'en'})
                geo = r.json()
            
                try:
                    cp_geo_displayname = geo[0]['display_name']
                    cp_geo_lat = geo[0]['lat']
                    cp_geo_long = geo[0]['lon']
                
                    cp_geo_adminlevel0_country = geo[0]['address']['country']
                
                    if 'state' in geo[0]['address']:
                       cp_geo_adminlevel1_st_prov_region = geo[0]['address']['state']
                    elif 'province' in geo[0]['address']:
                       cp_geo_adminlevel1_st_prov_region = geo[0]['address']['province']
                    elif 'region' in geo[0]['address']:
                       cp_geo_adminlevel1_st_prov_region = geo[0]['address']['region']
                    else:
                        if 'state' in geo[1]['address']:
                           cp_geo_displayname = geo[1]['display_name']
                           cp_geo_lat = geo[1]['lat']
                           cp_geo_long = geo[1]['lon']
                           cp_geo_adminlevel0_country = geo[1]['address']['country']
                           cp_geo_adminlevel1_st_prov_region = geo[1]['address']['state']
                        elif 'province' in geo[1]['address']:
                           cp_geo_displayname = geo[1]['display_name']
                           cp_geo_lat = geo[1]['lat']
                           cp_geo_long = geo[1]['lon']
                           cp_geo_adminlevel0_country = geo[1]['address']['country']
                           cp_geo_adminlevel1_st_prov_region = geo[1]['address']['province']
                        elif 'region' in geo[1]['address']:
                           cp_geo_displayname = geo[1]['display_name']
                           cp_geo_lat = geo[1]['lat']
                           cp_geo_long = geo[1]['lon']
                           cp_geo_adminlevel0_country = geo[1]['address']['country']
                           cp_geo_adminlevel1_st_prov_region = geo[1]['address']['region']
                        else:    
                            cp_geo_adminlevel1_st_prov_region = 'NULL'
                
                    if (cp_geo_displayname == geo[0]['display_name']):
                        if 'county' in geo[0]['address']:
                           cp_geo_adminlevel2_county = geo[0]['address']['county']
                        else:
                            cp_geo_adminlevel2_county = "NULL"
                    elif (cp_geo_displayname == geo[1]['display_name']):
                        if 'county' in geo[1]['address']:
                           cp_geo_adminlevel2_county = geo[1]['address']['county']
                        else:
                            cp_geo_adminlevel2_county = "NULL"
                
                    if (cp_geo_displayname == geo[0]['display_name']):
                        if 'city' in geo[0]['address']:
                            cp_geo_adminlevel3_city = geo[0]['address']['city']
                        elif 'town' in geo[0]['address']:
                            cp_geo_adminlevel3_city = geo[0]['address']['town']
                        elif 'locality' in geo[0]['address']:
                            cp_geo_adminlevel3_city = geo[0]['address']['locality']
                        else:
                            cp_geo_adminlevel3_city = "NULL"
                    elif (cp_geo_displayname == geo[1]['display_name']):
                        if 'city' in geo[0]['address']:
                            cp_geo_adminlevel3_city = geo[1]['address']['city']
                        elif 'town' in geo[0]['address']:
                            cp_geo_adminlevel3_city = geo[1]['address']['town']
                        elif 'locality' in geo[0]['address']:
                            cp_geo_adminlevel3_city = geo[1]['address']['locality']
                        else:
                            cp_geo_adminlevel3_city = "NULL"
                
                    if (cp_geo_displayname == geo[0]['display_name']):
                        if 'village' in geo[0]['address']:        
                            cp_geo_adminlevel4_vill_neigh = geo[0]['address']['village']
                        elif 'suburb' in geo[0]['address']:        
                            cp_geo_adminlevel4_vill_neigh = geo[0]['address']['suburb']
                        elif 'hamlet' in geo[0]['address']:        
                            cp_geo_adminlevel4_vill_neigh = geo[0]['address']['hamlet']
                        elif 'neighbourhood' in geo[0]['address']:        
                            cp_geo_adminlevel4_vill_neigh = geo[0]['address']['neighbourhood']
                        else:
                            cp_geo_adminlevel4_vill_neigh = "NULL" 
                    elif (cp_geo_displayname == geo[1]['display_name']):
                        if 'village' in geo[0]['address']:        
                            cp_geo_adminlevel4_vill_neigh = geo[1]['address']['village']
                        elif 'suburb' in geo[0]['address']:        
                            cp_geo_adminlevel4_vill_neigh = geo[1]['address']['suburb']
                        elif 'hamlet' in geo[0]['address']:        
                            cp_geo_adminlevel4_vill_neigh = geo[1]['address']['hamlet']
                        elif 'neighbourhood' in geo[0]['address']:        
                            cp_geo_adminlevel4_vill_neigh = geo[1]['address']['neighbourhood']
                        else:
                            cp_geo_adminlevel4_vill_neigh = "NULL" 
                        
                except:
                    cp_geo_displayname = "MANUAL: " + str(location)
                    cp_geo_lat = "NULL"
                    cp_geo_long = "NULL"
                    cp_geo_adminlevel0_country = "NULL"
                    cp_geo_adminlevel1_st_prov_region = "NULL"
                    cp_geo_adminlevel2_county = "NULL"
                    cp_geo_adminlevel3_city = "NULL"
                    cp_geo_adminlevel4_vill_neigh = "NULL"
            
                row = [str(id), str(cp_geo_displayname), str(cp_geo_lat), str(cp_geo_long), str(cp_geo_adminlevel0_country), str(cp_geo_adminlevel1_st_prov_region), str(cp_geo_adminlevel2_county), str(cp_geo_adminlevel3_city), str(cp_geo_adminlevel4_vill_neigh)]
                print row
                  
    #the main function
    if __name__ == "__main__":
        parse_json(urlData)

---

#### <a name="step6"></a>Step 6: Import your CSV to CartoDB
Using the output from the script above, I was able to create a new CSV file containing columns for **'cp_post_id'**, **'cp_geo_displayname'**, **'cp_geo_lat'**, **'cp_geo_long'**, **'cp_geo_adminlevel0_country'**, **'cp_geo_adminlevel1_st_prov_region'**, **'cp_geo_adminlevel2_county'**, **'cp_geo_adminlevel3_city'**, and **'cp_geo_adminlevel4_vill_neigh'** by copying the contents of the console into a text file and formatting it into CSV format. 

It always a good idea to give everything a last scan to make sure the script outputted everything correctly. I had created a fallback for the Display Name in case the address turned up no results. The text ‘MANUAL’ appeared in the display name column with the original data from the Location column so I knew to manually georeference those afterward. Also, while most of the time the result that I wanted the very first one returned, occasionally that led to unexpected results. For instance, on one of my addresses the first result returned was for a golf course instead of a city by the same name. By scanning the display name field I could tell which were incorrect and modified them accordingly.

Here is what I ended up with:

[[images/tutorial6.png]]

The data is now ready to import into CartoDB. If you have a lot of special characters, you might encounter problems uploading a CSV if you have un-escaped quotation marks or HTML data. You might try saving the CSV as Excel (XLSX) format first and then uploading. Using the _'New Dataset'_ tool in CartoDB, upload your data file. CartoDB will attempt to automatically georeference, just let it do its thing and we will run the georeferencer again once it is finished.

Your table in CartoDB should look something like this:

[[images/tutorial7.png]]
 
Notice the _“null”_ attributes in **‘the_geom’** column is the result of a failed CartoDB georeference attempt. So lets try again. Select **Edit > Georeference** and select the appropriate latitude and longitude columns and let the georeference run. You should see that **‘the_geom’** column now matches the data in latitude and longitude columns. You can also delete the **‘cartodb_georef_status’** column as there is no need for it. At this point, you can already use the _Map View_ to see the locations of your WordPress posts. The problem is that none of the WordPress data except for the Post ID is present in the dataset. This is where we will use CartoPress.

---

#### <a name="step7"></a>Step 7: Connect to CartoDB using CartoPress
While you are in CartoDB, take note of the table name that contains the data. In the screenshot above it is called **‘geodata’**. Install CartoPress if you do not already have it installed on your site, and navigate to the CartoPress Settings page. Input your CartoDB API Key and Username. For the Table Name, you will want to use the table name that you just uploaded to CartoDB. Click the **‘Connect to CartoDB’** button. You should receive an alert asking you to confirm that you want to use an existing table. Click **'OK'**.

[[images/tutorial8.png]]

A green check mark will appear next to your table name when connecting is finished. During this process, CartoPress has added additional columns for syncing WordPress data. You can see these empty columns in your table.
 
[[images/tutorial9.png]]

Go ahead and finish configuring the rest of the CartoPress settings and then we will run some Bulk Actions to get everything syncing.

[[images/tutorial10.png]]

---

#### <a name="step8"></a>Step 8: Running the Bulk Actions
As previously stated, in order for CartoPress to sync to CartoDB, the latitude and longitude data needs to be ‘present.’ And by _‘present’_ I usually mean inputted into the latitude and longitude fields in the Geolocator. If you go into any post, you should see that the latitude and longitude are being pulled from the CartoDB dataset that you connected to. Notice the _CartoDB ID_ located next to the settings panel toggle. 
 
[[images/tutorial11.png]]

If you click **'Update'** and check your CartoDB dataset, you can see that the data for the post has been synced. However, it would be annoying to have to go into each post and click the Update button. This is where the Bulk Actions come in handy.

First, we need WordPress to “see” the CartoDB geodata for each post. On the Post List Table, toggle the Select All button to select all of the posts on that page of the list table, and then under the Bulk Actions drop select the **'Update Post with CartoDB'** option and click **'Apply'**. This will save the CartoDB geodata to the _wp_postmeta_ table record for the post (the same thing happens when you edit a post individually). You will need to do this for each page of the list table. You don't need to worry about selecting posts that you purposely did not geocode and these will just be ignored.

[[images/tutorial12.png]] 

After finishing updating the posts with CartoDB geodata, we then need to sync everything back to CartoDB. This will sync all the default fields (Post Title, Permalink, etc.) and any additional fields set in the Settings to CartoDB. 

On the Posts List Table screen, select all of the posts again, but this time select the **'Restore to CartoDB'** action and click **'Apply'**. This will run the sync function for each post.

[[images/tutorial13.png]] 

Do this for all of the screens of the list table, and you’re done! All you of your published posts should be synced to CartoDB and any new posts or edits that you make to existing posts will automatically be updated in CartoDB.

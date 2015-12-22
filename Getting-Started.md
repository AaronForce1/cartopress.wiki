#Getting Started

###Installation
Installation is as simple as any other WordPress plugin. Just upload the zip file to the plugins directory in your WordPress distribution and ACTIVATE! The recent stable release should be located in the WordPress plugins directory, while the GitHub repository is be used for development purposes.

####Installation Requirements
CartoPress requires at least WordPress 4.3.

-----

###Basic Setup
You will need to have a CartoDB account to use CartoPress. If you do not already have an account visit https://cartodb.com/signup to create an account for free.

Once you have the plugin activated and have a CartoDB account, navigate to **Settings > CartoPress** to begin configuration.

####CartoDB Authorization
CartoPress authorizes changes to your CartoDB account using the API Key and your username (also known as your subdomain). You must input your **'Username'** and **'API Key'** into the required fields. Your API Key can be found by logging into your CartoDB account and visiting https://username.cartodb.com/your_apps where _'username'_ is your CartoDB username.

[[https://github.com/MasterBaideme1021/cartopress.wiki/blob/master/images/apikey.png|alt=apikey]]

####CartoDB Dataset
CartoPress works by syncing your WordPress data to a dataset (table) in CartoDB. It is best to let CartoPress create this dataset for you by entering a unique name in the field **'Table Name'** and clicking the **'Connect to CartoDB'** button. If the dataset has been successfully created, you should receive an alert message saying:

_'Your table has been successfully created in your CartoDB account. Please note it may take a few moments to appear. If you are currently logged into your account, you may need to refresh your browser to see it among your datasets.'_

A green checkmark will appear next to your dataset name after clicking **'OK.'** You can see this blank dataset by logging into your CartoDB account. Note that it sometimes takes a few moments for the table to appear and you might have to refresh the page one or two times.

If you would like to use an existing dataset, please see the section "Using an Existing CartoDB Table."

####Data Collection
You can choose which post types to add the CartoPress Geolocator to by checking the boxes under the **'Collect Data For:'** section. As of version 1.0, the options are **Posts**, **Pages** and **Media**. You must select at least one of these in order to use CartoPress (if you don't the geocoder will not appear, and there will be no way to save geo data).

The **Data Sync Options** sections contains additional attributes that are possible to sync to CartoDB. CartoPress will automatically sync the _Post Title, Summary Description, Permalink, Post Date,+ and all _Geo Data_ to your CartoDB account. You may also select from _Post Content, Categories, Tags, Featured Image, Post Format, Author,_ and _Custom Fields_. Checking these boxes will add these features to sync so they can be featured and styled in the CartoDB infobox.

_Note: Unchecking will not remove existing data from your CartoDB table. Any new data, however, will not sync._ 

----
###Using Custom Fields

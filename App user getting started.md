## Install the app from Splunk marketplace
* Navigate to your Splunk Enterprise web user interface, for example: http://yoursplunkserver:8000/ and login
* Go to Manage Apps
* Click on "Find more apps online"
* Using the search box, search for "Office 365"
* Click on "Install free"
* You may be asked to login with your Splunk.com credentials
* A message will appear indicating that the app was successfully installed

## Install the app from downloaded package
* Navigate to https://apps.splunk.com/app/1912/
* Download the latest version of the app
* Navigate to your Splunk Enterprise web user interface, for example: http://yoursplunkserver:8000/ and login
* Go to Manage Apps
* Click on "Install app from file"
* Click on "Choose file" to select the file on your local machine
* Select the downloaded package, like: "office-365-data-import_XXXX.tgz", where XXXX is the version number
* Click on "Open" on the dialog
* Click on "Upload"
* A message will appear indicating that the app was successfully installed

Next step? Create a new Office 365 steam and start importing data

## Create a new Office 365 stream

> Creating a new data is pretty straight forward

* From the top navigation menu item "Settings", client on "Data inputs" (under the DATA category)
* On the list of "Local inputs", find "Office 365 data import" and click on it
* Click on the "New" button to create a new Office 365 data stream
* Complete all the required fields:
	* Stream name: Name for your stream in Splunk
	* Office 365 report name: Choose the report you want to fetch
	* Office 365 email address: The email address you use to sign in to Office 365 for business
	* Office 365 password: The account password you use to sign in to Office 365 for business
		* Confirm password: Re-enter your password
* Optional fields:
	* Both "From date" and "To date" are not required to start fetching. 
		* If you do not enter a From and To date, the app will fetch data as far back as possible by the Office 365 reporting web service
	* Use "From date" and "To date" to make targeted queries against the Office 365 reporting web service

> Note that you **MUST** be a *Global Administrator* from your Office 365 tenant in order to fetch data from these reports. It is the same permissions that are required to see the reports on the Office 365 admin center!
>
> Note that data retention is defined by the service, not by the Splunk app. 

Upon saving the new data stream, the Splunk app will validate your credentials against the Office 365 reporting web service, to make you have access to the report. Why? Depending on your Office 365 subscription you might have access to all reports listed in the Splunk app.
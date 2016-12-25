#Requirement
## Accounts
### Radio.co's FTP account
You can get this Radio.co's dashboard > Settings > Advanced
### Dropbox account to put media and API key

1. Go to <https://www.dropbox.com/developers/apps>
2. Push "Create app" > "Dropbox API" > "App folder" > Input appropriate name
3. Make a note App key and App secret

### Another FTP account to put your podcast playlist
For example, your server that you use to publish your websites.

## Softwares
### Java JRE
If you haven't this program, please install by <https://java.com/download/>
### Our podcast creator software
Download the least zip archive from <https://github.com/magesusu/Podcast-Creater-For-Radio.co/releases> and extract it. 

## Environment
* Fast and stable internet connection
* Windows, Linux or Mac computer

# Settings
Go to extracted creator and set inside config folder.
## settings.txt
### Rado.co's FTP client settings
Input your Radio.co's FTP account.

[Example]
* hostname=purple.radio.co
* username=YOUR_SETTING_HERE
* password=YOUR_SETTING_HERE
* portno=21 (You don't need to change.)

### Local Pass Settings
If you have no reason, please keep this settings by default.

* localMediaFolder=download/
* podcastOutputPass=temp/feed.xml

### Dropbox Pass Settings
Please write where to put downloaded media in Dropbox.

[example]
* dropboxMediaDirectory=/media/

### Another FTP Client Settings
Please set the FTP account to upload your podcast playlist.

* xdomainHostname=YOUR_SETTING_HERE
* xdomainUsername=YOUR_SETTING_HERE
* xdomainPassword=YOUR_SETTING_HERE

## podcast.txt
This file used for building a podcast playlist.
playlist builder build fllowing way.
1. Add HEADER from header.xml
2. Add ITEMs(Automatically make from media files.)
3. Add FOOTER from footer.xml

So, you have to change header file to fit your station.
Footer have a close tags that you don't have to edit.

* show=YOUR_STATION_NAME_HERE
* header=config/header.xml
* footer=config/footer.xml

## dropbox_conf.app
Please put your API key and secret.
* "key": "YOUR_API_KEY_HERE",
* "secret": "YOUR_SECRET_KEY_HERE"

## dropbox_auth.auth
This file will make automatically by software. Don't touch it.

#Running

Just click run.bat (Windows) or run.sh (Linux and Mac).
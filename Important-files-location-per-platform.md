There are a series of configuration files, as well as specific locations, important to the operation of Ouisync App. 

Next we expose the different locations, in each platform, used for the different configuration files, or files download.


# Configuration files

| Platform | Path |
|:--------|:--------------------------------------------------------------------|
| Android | `/data/user/0/org.equalitie.ouisync/files/configs` |
| iOS     | `/var/mobile/Containers/Data/Application/<SANDBOX_HASH>/Library/Application Support/configs` |
| Windows | `C:\Users\<USER>\AppData\Roaming\org.equalitie\ouisync_app\configs` |
| Linux   | `/home/<USER>/.local/share/org.equalitie.ouisync/configs`|
| macOS   | |


# Application logs

| Platform | Path |
|:--------|:--------------------------------------------------------------------|
| Android | `/data/user/0/org.equalitie.ouisync/files/logs` |
| iOS     | `/var/mobile/Containers/Data/Application/<SANDBOX_HASH>/Library/Application Support/logs` |
| Windows | `C:\Users\<USER>\AppData\Roaming\org.equalitie\ouisync_app\logs\` |
| Linux   | `/home/<USER>/.local/share/org.equalitie.ouisync/logs`|
| macOS   | |


# Repositories database

| Platform | Path |
|:--------|:--------------------------------------------------------------------|
| Android | `/storage/emulated/0/Android/data/org.equalitie.ouisync/files` |
| iOS     | `/var/mobile/Containers/Data/Application/<SANDBOX_HASH>/Documents/ouisync` |
| Windows | `C:\Users\<USER>\Documents\Ouisync\` |
| Linux GUI  | `/home/<USER>/.local/share/org.equalitie.ouisync/repositories`|
| Linux CLI  | `/home/<USER>/.local/share/ouisync/repositories`|
| macOS   | |


# Downloaded files

| Platform | Path |
|:--------|:--------------------------------------------------------------------|
| Android | `/storage/emulated/0/Download/Ouisync` * |
| iOS     | |
| Windows | `C:\Users\<USER>\Downloads` ** |
| Linux   | `/home/<USER>/Downloads` ** |
| macOS   | |


\* The file is downloaded to this location by default.

** This is the default location used to open the File Explorer dialog. The user can select the final location as desired.
## Radarr/Sonarr

URL, API key standard affair, get the URL from the browser, and the API key from Settings - General. Once entered a connection test is made and if successful you can see a tick icon and clicking that will tell you what the response was. 

Base Folder allows you to use a pre-folder to the full path reported by Radarr/Sonarr. A good example of this is if your running Radarr/Sonarr on Linux and your running Compressarr on Windows, you can map a drive letter to the same drive Radarr is looking at and it'll translate the video paths to the drive. 

## Settings
### Always calculate SSIM after encoding
If you choose to Auto Import a video and require a minimum SSIM to do so; SSIM will be calculated. What this option does is forces the process to calculate SSIM every time a video is successfully encoded. This allows you to check the visual quality of the output files without importing them and doing so manually later.

### Cache Media Information for faster job initialisation
When calculating the arguments required for FFmpeg; Compressarr needs to know what streams are available. This information isn't, reliably and accurately, available from Radarr/Sonarr, so FFprobe is used. This can take a little time and is made quicker by saving it to and loading it from cache. A general estimate of around 10kb is required per video.

### Insert file names into FFmpeg previews
You can preview the command that will be run by FFmpeg after a Job has been initialised; clicking the (i) icon next to the file name, in the job, will expose information about the FFmpeg process to be, or has been, run. If you insert the names of the files you can copy and paste this argument string right into the command line and you'll see FFmpeg do its thing, or not if your debugging an issue and need more info.

### Sample length for calculating best profile values
When auto calculating the preset options to use, this determines the length of the video to sample. It always skips the first minute then takes a sample. Longer sample times will give more accurate results. However, this will increase speculation time. 2 minutes is where I found a good balance, anything less than that can result in all options giving the same file size. 

### Log level
Kinda obvious, this uses Microsoft [log levels](https://docs.microsoft.com/en-us/dotnet/core/extensions/logging?tabs=command-line) to determine what to report in the logs. If you look in the appsettings.json file in the config directory of the app you can specify console and file logging options separately. 
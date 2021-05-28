So this is the home page and where the magic* happens. If you need to do anything before you can start processing video's this is where it'll tell you. Once the prerequisites have been done, the checklist will disappear and you can add jobs, in a similar way to adding Presets.

## New Job
* Pick your Filter from Radarr/Sonarr
* Pick a Preset from FFmpeg
* Tell Compressarr where to encode the files to. It's not clever enough to rename the video files so if you don't choose a folder and the container isn't changing the file extension you're going to get collisions. 

### Auto Import
This option tells Radarr/Sonarr that there's a new file for a specific Movie/TV Episode - please import it. Just like a manual import, in fact, it's exactly like doing a manual import, only we've automated it. So anything Radarr/Sonarr normally does, i.e. reject it or move old files to a folder it will still do.

Minimum SSIM is, in layman's terms; The resultant video must look this percentage like the original. It's never going to be 100%, if it was the file size would be massive, that's just the way re-encoding video works. There's always lost data at the same bit rate. 

Maximum Compression is, in pretty much the same way as SSIM is for likeness, for the compression ratio of the resultant file

So ideally you'd want the result to be as close to the original video as possible, and be smaller than the original. So 95% and 100%, respectively, is a good example.

Once the job has been saved it will check that it has all the permissions to complete the task and can find all the files. 

Once that's done, it'll initialise the job. This is an integral part of the whole process and sets up the foundation for everything that happens after that. You can trigger an initialisation by clicking the orange sync icon in the top right. Also, it will initialise whenever it's finished or errored as a next step.

On the initialised screen you can see all the files that it's going to process as well as an (i) icon to get more information. A big button (more on that in a bit) and a log. The log will give you colour coded messages about what's going on, but each video has an (i) icon that will give you more information about the specifics of that particular encoding task.

#### The big button
The big button basically advances the job to the next stage, be that start encoding, stop encoding (Cancel), or re-initialise. It will also tell you what's currently going on. This is replicated in an info chip in the compressed job view. 

## When a Job is running
One of the work items will get a spinner next to it, and one or more of the following things will appear/happen:
* If Auto calculation is required you will see a set of tables showing the working out of the right option
* You'll see FFmpeg results appearing in the column next to the name of the active job, this will happen once for encoding and once again for SSIM check if required.
* Any errors will be briefly summarized in the log window and should be shown as a red cross in the Finished column. There are occasions, that I have yet to identify, when the finished column will get a red cross in it but everything went fine. 
* If you click the (i) you'll get to see the command passed to FFmpeg.

Only one job can be run at a time, but if you start a second one it will wait until the first one has finished and then start itself, and it'll show "Waiting".


\* There's no magic, sorry.
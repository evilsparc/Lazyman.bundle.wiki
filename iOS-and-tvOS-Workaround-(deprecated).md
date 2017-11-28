### This workaround should no longer be required for iOS or tvOS clients, but is being archived here in case the steps are useful for other purposes.
  * **Workaround Summary:**
    
    Copy and modify the iOS.xml profile to your Plex data directory to disable Direct Play of HTTPS Live Streaming content.

    _Note: This should also work for the tvOS.xml (or really any default device) profile._

  * **Workaround Steps:**
 1. Locate the iOS.xml file in the Plex install directory (note this location for later).
 2. Locate your Plex [data directory](https://support.plex.tv/hc/en-us/articles/202915258-Where-is-the-Plex-Media-Server-data-directory-located-) and create a new folder called **Profiles**.
 3. Copy the iOS.xml file (from the directory noted in step 1) to the newly created **Profiles** folder.
 4. Modify the iOS.xml file and ensure the following lines are commented out (top line is already a comment, use the `<!--` and `-->` notation on the next line to match). Your file should have two lines that look like this:  
```
<!-- Allow Direct Play of HLS content  -->
<!-- <VideoProfile protocol="hls" container="mpegts" codec="h264" audioCodec="aac" /> -->
```
 5. Save the file and restart PMS.
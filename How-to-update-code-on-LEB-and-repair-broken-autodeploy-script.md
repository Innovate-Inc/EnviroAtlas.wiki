This application is configured to automatically deploy updates to the leb.epa.gov development server when pull requests are merged with the master branch. If that automated deployment doesn't seem to be working there are two fixes - a manual pull, and a fix to the autodeploy script. Full background on the autodeploy script is captured in the notes for issue #17, this is just a summary.

## Manual Pull

Remote desktop to leb.epa.gov, go to D:\Public\Data\CodeRepository\EnviroAtlas_WAB, right click anywhere in the folder and choose "Git Bash Here". At the command line that appears, type:

`git pull`

if this is the first time you've pulled, you may be prompted for your github credentials. To cache these for later, enter this command:

`git config --global credential.helper wincred`

and then perform a pull and your credentials will be securely cached on the machine. If the pull succeeds, you'll either see a listing of all the files that have been updated, or a message saying the repository was already up to date. 

## Fixing the Autodeploy script

The connection between Git and the LEB server is made via a secure tunnel and the free service ngrok.io. This service accepts JSON payloads from GitHub notifying the script about changes, and if the payload is correct, it triggers a `git pull` request similar to the manual pull described above. The free service assigns our client a URL for receiving those requests, and that URL changes every time the server is restarted. The most common reason the autodeploy script breaks is that the server has been rebooted and a new URL has been assigned, and that new URL needs to be registered with the EnviroAtlas GitHub site.  To find the new url, open Chrome or Firefox on the LEB server (IE won't work) and go to:

http://localhost:4040/status

this should indicate that ngrok is online and awaiting requests, and will display the URL - something like 	https://90799ae8.ngrok.io.  Copy this URL (make sure it's the HTTPS one and not the HTTP one) and go to the Webhooks page for this repository:

https://github.com/Innovate-Inc/EnviroAtlas/settings/hooks

You will probably see an ngrok URL that doesn't match the new URL you just found. Click "Edit" next to the listed web hook (you will likely be prompted for your GitHub password) and paste in the new updated URL. Save and you should be set - any new pull requests will be automatically deployed. If you haven't already pulled down the latest code, it's best to do a manual pull (described above).

A second reason why the script might be broken is that there is a GitAutoDeploy service running under Torrin Hultgren's windows account (which is necessary to access Torrin's cached GitHub credentials to perform the pull). If Torrin hasn't updated his windows password that's running the service, the service will break, and/or, if either his GitHub account or Windows account is no longer valid, the service will need to be switched to run under the account of a user who has cached appropriate GitHub credentials (caching credentials described above).  
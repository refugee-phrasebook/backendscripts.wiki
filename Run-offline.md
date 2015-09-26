# offline
after you install are dependencies you can run the package offline. <br>

edit the file _runall.sh_ and comment the line containing _01_download.sh_ (add a # symbol)<br>
it should look like this<br>
`# bash 01_download.sh`

be aware - you do not get the current translations but use older snapshot-data from the package
so: before you get offline try to get an update of all data running `bash 01_download.sh` 1x.

please keep the downloaded zip because running cleanall.sh will also clean up the download-directories!

and: make backups. Of your system!

# try it offline
download a live-linux you like, download Tex-Live, download a snapshot and get offline Try to install and run everything. If it works - great. If not - post a hint in the issues. Maybe you want to start a list with dependencies?

One goal would be to get everything on a usb-pendrive and distribute copies of itself as long as license-requirements permit it.
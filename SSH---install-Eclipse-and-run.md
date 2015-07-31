# Install Eclipse remotely

1 - Log into the server via SSH using the forward X '-X' flag (note: you will need to use -X for every ssh login)

`ssh -X <username>@<hostname>`

2 - Make a directory in your home folder

`mkdir <eclipse-version>`

3 - Enter this directory

`cd <eclipse-version>`

4 - Use wget to download a version of Eclipse. (note: you will need to get the url from the Eclipse website, follow the download instructions on the Eclipse website until you see "If the download doesn't start in a few seconds, please click here to start the download." the link is embedded in "click here".)

`wget http://address.of.eclipse.download.site`

5 - Extract the tar file

`tar -xvf <.tar file>`

6 - Enter the eclipse folder

`cd eclipse`

7 - Start eclipse

`./eclipse`

# Run Eclipse remotely

1 - Log into the server

`ssh -X <username>@<hostname>`

2 - Navigate to your eclipse installation folder. (note: this assumes you followed the above installation instructions).

`cd <eclipse-version>/eclipse`

3 - Run Eclipse

`./eclipse`

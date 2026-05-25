# win95-docker
Windows95 on Docker using VNC

This is Windows 95 in docker using VNC.

This docker file was modified from https://github.com/theonemule/x86box-docker.

I'm having difficulty getting the mouse to work other than the <right button>.

To build with the docker engine:
```console
docker build -t win95-docker .
```

To run in port 80:
```console
docker run -p 80:80 win95:latest
```

Open a web bvrowser in your localhost -- your IP -- and you should get the web page served by your container.  Click on the vnc.html and the password should be  'password1'.  Run the image and viola!


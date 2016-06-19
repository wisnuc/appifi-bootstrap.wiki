appifi-bootstrap is a NodeJS server app for downloading, installing, and uninstalling appifi.

The appifi projects are split into two projects, one for development and the other for automatic deployment. The latter is named as appifi-tarball.

appifi-bootstrap consumes the github release apis of appifi-tarball project to work. It also keeps track of the locally cached releases. To make life easier, it packs the release file into the tarball when downloading a release.

There is an installation folder for appifi to work. Each time the user choose to install a specific release, the corresponding tarball are extracted into this folder. When user starts appifi, appifi-bootstrap will launch the app using Node.js child process spawn method.

```
/wisnuc
  /appifi          # appifi installation/working folder
  /appifi-cache    # appifi tarballs
  /appifi-config   # appifi configuration file
  /bootstrap       # appifi bootstrap working folder
    /tmp           # tmp folder for appifi bootstrap
  /bootstrap-cache # appifi bootstrap tarballs
```

appifi bootstrap, by itself, may be updated. But a simple logic is used. If a new non-pre-release release is found, it will be downloaded into bootstrap-cache folder automatically. And next time when system reboots, the startup scripts will:

* remove the boostrap folder
* mkdir bootstrap folder
* extract the latest release of appifi-bootstrap
* launch it


# Dependencies

node.js

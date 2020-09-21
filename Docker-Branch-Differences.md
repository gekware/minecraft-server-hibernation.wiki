# General

Keep READMEs in Docker branch as is, as they are used for display on Dockerhub.

# Go Script

* Use screen instead of systemctl
* No need for `var cmdIn io.WriteCloser` around line 62, since Docker runs with Linux.
  * No need for OS specific start and stop sequences in functions `StartMinecraftServer` and `StopEmptyMinecraftServer`
* Flag parsing in the beginning of the main function is added

# Python Script

* Nothing yet. Have a look at [Issue #17](https://github.com/gekigek99/minecraft-vanilla-server-hibernation/issues/17).

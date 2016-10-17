###Toolchain Disk Usage

Space required for the source, build and sysroot files:

```
jmcadden@kd-sesa:sysroot $ du -sh default/*
4.1G    default/Debug
3.8G    default/Release
jmcadden@kd-sesa:sysroot $ du -sh default/Debug/*
2.1G    default/Debug/build
14M  default/Debug/deps
1.3G    default/Debug/src
771M    default/Debug/usr
jmcadden@kd-sesa:sysroot $ du -sh default/Release/*
1.9G    default/Release/build
14M default/Release/deps
1.3G    default/Release/src
648M    default/Release/usr
```
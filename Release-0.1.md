mesos-module-dvdi 0.1
===
The `0.1` release should enable external volume functionality for existing frameworks that can manipulate the `ExecutorInfo` and `Environment Variables`.    
- Docker build image support for building `mesos-module-dvdi`
- Support for the following isolator semantics
 - prepare
 - unprepare
 - recover
- Support for the following Volume semantics
 - Mount
 - Unmount
- Multiple volume support
- Volume options should be available for Volume properties
- Volume options should be available for Filesystem options
- Mesos agent failure scenarios should be covered for proper handling of mounts/unmounts
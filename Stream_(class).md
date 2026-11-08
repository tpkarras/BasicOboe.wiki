**Stream** is the core class of BasicOboe responsible for interfacing with Oboe and whatever Java code you choose to write.

### Core functions

* **Constructor:**
```java
public Stream(@Nullable AudioDeviceInfo InputDevice, @Nullable AudioDeviceInfo OutputDevice) throws Exception
```
Takes AudioDeviceInfo's device IDs and instantiates the class with them. You will have to use AudioManager to retrieve an AudioDeviceInfo instance.
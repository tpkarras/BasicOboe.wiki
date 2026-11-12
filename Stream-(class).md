**Stream** is the core class of BasicOboe responsible for interfacing with Oboe and whatever Java code you choose to write.

### Core functions

#### **Constructor:**
```java
public Stream(@Nullable AudioDeviceInfo InputDevice, @Nullable AudioDeviceInfo OutputDevice) throws Exception
```
Takes AudioDeviceInfo's device IDs and instantiates the class with them. You will have to use AudioManager to retrieve an AudioDeviceInfo instance.
#### **Initialization and Operation:**
```java
public void initialize(@NonNull Context context) throws Exception
```
Takes prior settings (if set) and uses them to create and open a stream. Oboe requires you to have a valid package name hence why you must pass a context from the applicaiton.

```java
public void terminate() throws Exception 
```
Terminates active Oboe session.

```java
public ByteBuffer getInput() throws Exception
```
Retrieves a ByteBuffer of raw input in set format from active microphone/USB device acting as input.

```java
public void sendOutput(ByteBuffer samples) throws Exception
```
Sends a ByteBuffer of raw input in set format to active output device.

#### **Retrieval:**
> [!NOTE]
> Get functions retrieve an integer array containing one or two elements. (If in duplex mode, Index 0 is input and index 1 is output.)
```java
public int[] getSampleRates() throws Exception
```
Gets sample rate(s) from active Oboe session.

```java
public int[] getChannelCounts() throws Exception
```
Gets channel count(s) from active Oboe session.

```java
public int[] getChannelMasks() throws Exception
```
Gets channel mask(s) from active Oboe session.

```java
public int[] getDeviceIds() throws Exception
```
Gets device ID(s) from active Oboe session.

```java
public String[] getFormats() throws Exception
```
Gets format(s) from active Oboe session.

```java
public boolean[] getSharingModes() throws Exception
```
Gets the current sharing mode(s) from active Oboe session.

```java
public int[] getContentTypes() throws Exception
```
Gets the current content type(s) from active Oboe session.

> [!NOTE]
> Classes containing static constants can be found in the package "org.tpkarras.basicoboe.bridge.constants".
```java
public void setFormat(@NonNull int format) throws Exception
```
Sets format to be used by Oboe, [Must be one of the options provided by Oboe.](https://github.com/google/oboe/blob/main/docs/FullGuide.md#audio-format)

```java
public void setInputSampleRate(int sampleRate) throws Exception
```
Sets sample rate for the input stream to be used by Oboe.

```java
public void setOutputSampleRate(int sampleRate) throws Exception
```
Sets sample rate for the output stream to be used by Oboe.

```java
public void setInputChannelCount(int channels) throws Exception
```
Sets the amount of channels the input stream will use.

```java
public void setOutputChannelCount(int channels) throws Exception
```
Sets the amount of channels the output stream will use.

```java
public void setInputChannelMask(@NonNull int[] channelMasks) throws Exception
```
Sets the channel mask to be used by the input stream.

```java
public void setOutputChannelMask(@NonNull int[] channelMasks) throws Exception
```
Sets the channel mask to be used by the output stream.

```java
public void setAudioAPI(int audioAPI) throws Exception
```
Sets the audio API to be used by Oboe.

```java
public void setPerformanceMode(int mode) throws Exception
```
Sets the performance mode to be used by Oboe.

```java
public void setInputSharingMode(boolean mode) throws Exception
```
Sets the input sharing mode to be used by Oboe. "false" is Shared, "true" is Exclusive.

```java
public void setOutputSharingMode(boolean mode) throws Exception
```
Sets the output sharing mode to be used by Oboe. "false" is Shared, "true" is Exclusive.

```java
public void setFramesPerCallback(int frames)
```
Sets the amount of frames the callback/engine receives.

```java
public void setInputSpatialization(boolean isSpatial) throws Exception
```
Sets a flag on the input stream indicating that content is already spatialized.

```java
public void setOutputSpatialization(boolean isSpatial) throws Exception
```
Sets a flag on the input stream indicating that content is already spatialized.


```java
public void setInputUsage(int usage) throws Exception
```
Sets the use case on the input stream.

```java
public void setOutputUsage(int usage) throws Exception
```
Sets the use case on the output stream.

```java
public void setInputContentType(int contentType) throws Exception
```
Sets the content type on the input stream.

```java
public void setOutputContentType(int contentType) throws Exception
```
Sets the content type on the output stream.

```java
public void setSampleRateConversionQuality(int mode) throws Exception
```
Sets the sample rate conversion quality mode to be used by Oboe.
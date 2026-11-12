Sometimes Google Oboe can get confusing, you have to know what is what and which is which. Though BasicOboe is an easier way of using Oboe, not everything can truly be easy.

This page describes the terminology in regards to Oboe.

## Terminology

* **Channels:** The number of channels an audio device can provide irregardless of input/output status.
* **Sample Rate:** The number of times a sound is played, higher frequencies net increased detail for specific use cases. _[(constants/SampleRate)](https://github.com/tpkarras/BasicOboe/blob/master/bridge/src/main/java/org/tpkarras/basicoboe/constants/SampleRate.java)_
* **Channel Mask:** A integer of OR'd integers that play sounds from certain speakers. _[(constants/ChannelMask)](https://github.com/tpkarras/BasicOboe/blob/master/bridge/src/main/java/org/tpkarras/basicoboe/constants/ChannelMask.java)_
* **Audio API:** The API used to access and play sounds on Android. The two are AAudio (which is newer) and OpenSL_ES (which is older). _[(constants/AudioAPIs)](https://github.com/tpkarras/BasicOboe/blob/master/bridge/src/main/java/org/tpkarras/basicoboe/bridge/constants/AudioAPIs.java)_
* **Format:** A design that contains information pertaining to certain lossy/lossless formats. _[(constants/Format)](https://github.com/tpkarras/BasicOboe/blob/master/bridge/src/main/java/org/tpkarras/basicoboe/constants/Format.java)_
* **Performance Mode:** A specific mode that tunes the performance depends on your use case, options are "LowLatency", "PowerSaving" and "PowerSavingOffloaded". _[(constants/PerformanceMode)](https://github.com/tpkarras/BasicOboe/blob/master/bridge/src/main/java/org/tpkarras/basicoboe/constants/PerformanceMode.java)_
* **Sharing Mode:** A specific mode that allows for the device to be exclusive to the stream or shared with others. _[(constants/SharingMode)](https://github.com/tpkarras/BasicOboe/blob/master/bridge/src/main/java/org/tpkarras/basicoboe/constants/SharingMode.java)_
* **Usage:** An identifier specifying a specific use case that Android handles internally. _[(constants/Usage)](https://github.com/tpkarras/BasicOboe/blob/master/bridge/src/main/java/org/tpkarras/basicoboe/constants/Usage.java)_
* **ContentType:** An identifier specifying which type the content is which Android handles internally. _[(constants/ContentType)](https://github.com/tpkarras/BasicOboe/blob/master/bridge/src/main/java/org/tpkarras/basicoboe/constants/ContentType.java)_
* **SampleRateConversionQuality:** A setting specifying whether the sample rates get converted and the quality of which the sample rate is being converted _[(constants/SampleRateConversionQuality)](https://github.com/tpkarras/BasicOboe/blob/master/bridge/src/main/java/org/tpkarras/basicoboe/constants/SampleRateConversionQuality.java)_
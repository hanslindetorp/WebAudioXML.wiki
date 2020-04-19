The [[DeviceOrientation Events|https://developer.mozilla.org/en-US/docs/Web/API/Detecting_device_orientation]] are a bit experimental at the time writing this documentation, but there is an implementation that might work on different platforms. It needs to be activated through a Pointer interaction calling webAudioXML.requestDeviceOrientation() to work. If set up properly, the platform supports DeviceOrientation and the user allows the page to use DeviceOrientation, the following variables will be stored and possible to use as values as a "follow"-attribute described on the [[Parameters]] pages:

* alpha
* beta
* gamma

Read more about DeviceOrientation and DeviceMotion: https://developer.mozilla.org/en-US/docs/Web/Guide/Events/Orientation_and_motion_data_explained
The HTML CustomElement <waxml-xy-area> is a two-dimensional interactive controller. It supports one or several handles to be moved within a circular or squared area. The handles can be set to restrict their movement to the x, y or both axis. Read more about the handles at [[waxml-xy-handles]].
The <waxml-xy-area> element can have the following attributes:

* background-color: CSS color for background
* grid-color: CSS color for grid
* external-control: 
* width: width in pixels
* height: height in pixels
* type: square or circle

Ex.1
A simple, circular xy-area with one handle:
<img src="https://raw.githubusercontent.com/hanslindetorp/WebAudioXML/master/wiki/img/waxml-area.png" title="Circle with handle" width="200" height="auto" />
![Circle with handle](https://raw.githubusercontent.com/hanslindetorp/WebAudioXML/master/wiki/img/waxml-area.png =300x300)

Ex.2
An xy-area with separate handles for different audio files and the listener to preview spacial audio using [[ObjectBasedAudio]] elements:
![3D-audio panning](https://raw.githubusercontent.com/hanslindetorp/WebAudioXML/master/wiki/img/3D-audio.png =300xauto)
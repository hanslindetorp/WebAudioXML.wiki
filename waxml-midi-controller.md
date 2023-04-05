The <waxml-midi-controller> is an HTML Custom Element for adding an interactive keyboard or launchpad that can trig and control your audio objects in WebAudioXML. It can also reflect incoming MIDI data (using WebMidiAPI) and be controlled by the computer keyboard. The type of the controller is specified with the attribute "type".

### Attributes:
* type: "keyboard" or "launchpad"
* width: width in pixels
* height: height in pixels
* min: MIDI note number for lowest key
* keyCommands: string with the order of computer keys that controls the element, e.g. "qwertyuiop"
* midiIn: "true" or "false"
* labels: comma-separated string with any values to superimpose on the keys/pads. E.g. key-commands or note names.
* hoverColor: CSS-color when hovering over a key/pad
* activeColor: CSS-color when a key/pad is pressed
* selectedColor: CSS-color when a key/pad is selected (typically set by using javascript to indicated a certain key/pad or a chord) 



## Keyboard
HTML:
```HTML
<waxml-midi-controller type="keyboard" width="400" height="100" min="36" max="84" ></waxml-midi-controller>

```
<img src="https://raw.githubusercontent.com/hanslindetorp/WebAudioXML/master/wiki/img/keyboard.png" title="MIDI Keyboard" width="400" height="auto" />

### Attributes:
* max: MIDI note number for highest key


## Launchpad

HTML:
```HTML
<waxml-midi-controller width="400" height="400" min="34" cols="8" rows="8" type="launchpad" scale="minor" labels="abcdefg" overlap="5" keyCommands="zxcvbnmasdfghjklöäqwertyuiopå" midiIn="true"></waxml-midi-controller>

```
<img src="https://raw.githubusercontent.com/hanslindetorp/WebAudioXML/master/wiki/img/launchpad.png" title="MIDI LaunchPad" width="400" height="auto" />

### Attributes:
* cols: The number of column in the grid
* rows: The number of rows in the grid
* scale: Musical scale name ("major", "minor", "pentatonic", "blues" or "chromatic") or a comma-separated list of values describing the scale pattern e.g. "0,2,4,5,7,9,11,12" for major and "0,2,3" for diminished scale. Read more on [[Parameter Mapping]].
* overlap: The number of pads on each row that overlaps the notes in the previous row (below).  
* rootColor: CSS-color to mark the root note (measured from the note specified with the "min"-attribute)
* padMargin: The margin between the pads
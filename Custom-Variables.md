Except for the built in variables supported in WebAudioXML for [[Touch]], [[Pointer]] and [[DeviceOrientation]] there is a possibility to connect an audio parameter to any variable set by an external function in javascript. If set to a Number value, WebAudioXML can map it to an Audio Parameter in a similar manner as any built in variable. To set a custom variable, a javascript command has to be called and to follow the same variable, it has to be specified as the "follow" variable for that [[parameter|Parameters]]:

In javascript:
```javascript
webAudioXML.setVariable(variableName, value);
```

In XML:
```XML
<frequency follow="variableName" map="0,100,0,10000"></frequency>
```
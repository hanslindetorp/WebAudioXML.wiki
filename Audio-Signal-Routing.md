The output of (almost) any element can be changed from the default behavior specified by its parent element (whether it's a [[Mixer]], [[Chain]], [[Voice]] or [[Synth]] element) to a specific target. This target is specified using standard [[CSS Selectors|https://www.w3schools.com/cssref/css_selectors.asp]]. This means that a target element must have an ID or a class name and the source element must have its "output"-attribute set to that value. This example shows how to connect the output of a [[Synth]] to the input of a [[Chain]] in a [[Mixer]]:

```XML
<Synth output="#ch1">
...
</Synth>


<Chain id="ch1">
...
</Chain>
```

In this way, it's possible to create a feedback loop in a delay:

```XML
<Chain id="delay">
  <DelayNode delayTime="500" maxDelayTime="2000"></DelayNode>
  <GainNode gain="-3dB"></GainNode>
  <BiquadFilterNode frequency="20000"></BiquadFilterNode>
  <Send output="#delay"></Send>
</Chain>
```

or sending a signal to a reverb bus:

```XML
<Chain id="ch1">
  <Send output="#reverb" gain="-3dB"></Send>
</Chain>

<Chain id="reverb">
  <ConvolverNode src="fx/large-bottle-hall.wav"></ConvolverNode>
</Chain>
```
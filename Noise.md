Noise is an element generates white noise.

### Attributes:
* output - "next", "parent", "none" or any valid CSS selector (id or className)
* class
* id


### Example

```XML
<?xml version="1.0" encoding="UTF-8"?>
<Audio version="1.0">

    <Noise output="next" />
    <BiquadFilterNode type="bandpass" Q="5" />

</Audio>
````
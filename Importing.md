*jscanify* is designed to work in any browser or Node.js environment.

### npm

```js
$ npm i jscanify
import jscanify from 'jscanify'
```

> [!NOTE]  
> Using *jscanify* in Node.js requires one extra step. See [wiki: getting started](https://github.com/puffinsoft/jscanify/wiki/Getting-started) for more information.

### cdn

We recommend jsDelivr, although [cdnjs](https://cdnjs.com/libraries/jscanify) is also an option.

```html
<script src="https://docs.opencv.org/4.7.0/opencv.js" async></script>
<!-- warning: loading OpenCV can take some time. Load asynchronously -->
<script src="https://cdn.jsdelivr.net/gh/ColonelParrot/jscanify@master/src/jscanify.min.js"></script>
```

OpenCV.js can take some time to load. Therefore, we recommend you wrap your *jscanify* code in a `load` event listener, like so:

```js
window.addEventListener("load", function(){
    const scanner = new jscanify();
    // your jscanify code here...
})
```

<hr />

**Next step**: [getting started](https://github.com/puffinsoft/jscanify/wiki/Getting-started)
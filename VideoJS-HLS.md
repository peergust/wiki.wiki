## Integration
#### Adding Styles
Add video.js css file to your _head_.
```html
<link href="//samples.core.peergust.com/assets/flowplayer/dist/skin/minimalist.css" rel="stylesheet" />
```
#### Adding Video
Add a HLS playlist to HTML body.
```html
<video
  class="video-js"
  preload="auto"
  width="640"
  height="264"
  controls
  data-setup="{}">
  <source
    src="http://sample.vodobox.net/skate_phantom_flex_4k/skate_phantom_flex_4k.m3u8"
    type="application/x-mpegURL" />
</video>
```

#### Adding Scripts
Scripts files should be added right before the closing _body_ tag.
##### video.js
Please be sure that you're using the latest version of video.js and videojs-contrib-hls.
```html
<!-- video.js -->
<script src="//samples.core.peergust.com/assets/video.js/dist/video.min.js"></script>

<!-- video.js hls plugin -->
<script src="//samples.core.peergust.com/assets/videojs-contrib-hls/dist/videojs-contrib-hls.min.js"></script>
```

###### gust.js
You should add the key you get from PeerGust panel to script url as _key_ query paramater while adding gust.js and gust.js plugins.
```html
<!-- gust.js -->
<script src="//core.peergust.com/gust.js?key=YOUR_KEY"></script>

<!-- plugins/videojs.hls.js (hls support plugin for VideoJS) -->
<script src="//core.peergust.com/plugins/videojs.hls.js?key=YOUR_KEY"></script>
```

#### Initialize Gust
Also see details of [Gust Object](https://github.com/peergust/wiki/wiki/Gust-Object)
```html
<script>
  Gust();
</script>
```

#### Conclusion
All set. You should be seeing the video playing via PeerGust infrastructure.
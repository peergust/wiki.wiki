## Integration
#### Adding Styles
Add video.js css file to your _head_.
```html
<link href="//samples.core.peergust.com/assets/video.js/dist/video-js.min.css" rel="stylesheet" />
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

## Sample Configuration
```html
<!doctype html>
<html>
  <head>
    <title>VideoJS HLS VOD</title>
    <link href="//samples.core.peergust.com/assets/video.js/dist/video-js.min.css" rel="stylesheet">
    <style>
      .title {
        font-family: sans-serif;
      }
      .video {
        width: 540px;
      }
    </style>
  </head>
  <body>
    <h3 class="title">VideoJS HLS VOD</h3>

    <main>
      <video class="video-js video"
        controls
        preload="auto"
        width="640"
        height="264"
        data-setup="{}">
        <source src="http://sample.vodobox.net/skate_phantom_flex_4k/skate_phantom_flex_4k.m3u8"
          type="application/x-mpegURL" />
      </video>
    </main>

    <!-- VideoJS latest version & VideoJS Contrib HLS latest version -->
    <script src="//samples.core.peergust.com/assets/video.js/dist/video.min.js"></script>
    <script src="//samples.core.peergust.com/assets/videojs-contrib-hls/dist/videojs-contrib-hls.min.js"></script>

    <!-- GustJS & GustJS VideoJS HLS Plugin -->
    <!-- NOTE: replace the keys with your own -->
    <script src="//core.peergust.com/gust.js?key=YOUR_KEY"></script>
    <script src="//core.peergust.com/plugins/videojs.hls.js?key=YOUR_KEY"></script>

    <script>
      // initialize GustJS with or without options.
      var options = {
        loadImages: false, // default false
        waitReady: true, // default true
      }
      Gust(options);
    </script>
  </body>
</html>
```
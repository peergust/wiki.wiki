## Integration
Gust object has a method called `Request` which comforts XMLHTTPRequest interface as a replacement to it. All you need to do is using Request instead XMLHTTPRequest on your data fetching requests. After this quick change on your video player everything will be same as before but you'll be using PeerGust infrastructure.

## Example
This our videojs-contrib-hls support plugin for Gust. You can see that how simple is integration. `videojs.Hls.xhr.beforeRequest` called before each xhr request by videojs-contrib-hls. The function receives options as a paramater and it hosts an xhr prop. We simply initialize a new Request here and assign to xhr then return options. videojs-contrib-hls will use Request instead XMLHTTPRequest from now on.
* [See](https://github.com/videojs/videojs-contrib-hls#hlsxhr) here for more information about `beforeRequest`.
* videojs-contrib-hls uses [Raynos/xhr](https://github.com/Raynos/xhr) as it's xhr module. [See](https://github.com/Raynos/xhr#optionsxhr) details of it's xhr option.
```ts
import {Request} from 'gust';
import videojs from 'video.js';

videojs.Hls.xhr.beforeRequest = function(options) {
  options.xhr = new Request;
  return options;
};
```
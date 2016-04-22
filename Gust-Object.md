## Gust(options?)
After gust.js added to page _Gust_ object will be available within _window_ context. Gust must be initialized once to be activated on page. Gust object also can receive options.

### Options
##### waitReady (default: true)
Wait Gust to get ready before fetching any data. It'll fallback to actual resource provider(server) if set to false until getting ready.
##### loadImages (defaut: false)
Gust also will load images on page even on SPAs if enabled.

### Methods
##### Request (XMLHTTPRequest compatible)
[See](https://github.com/peergust/wiki/wiki/Custom-Player) how to craft your own Gust.js plugin for any player.

## Example Usage
```ts
var options = {
  loadImages: true
};

Gust(options);
```
# Call it from a web page

A page on any site can read the API. Uploads are the exception.

Every answer under `/api/v1/` may be read from any origin, errors included. So a church’s website can list its messages with a few lines and no server of its own:

```javascript
const church = "https://watch.harborlight.example/api/v1/churches/harbor-light";

const answer = await fetch(`${church}/search?q=advent`);
const found = await answer.json();
for (const message of found.media_items) show(message.title);
```

## Tokens, never cookies

The API reads its token from `Authorization` and nowhere else. Don’t put a person’s token in a public page: whoever opens the page could use it.

## Play a message in the page

Ask for its address with [Get a playback address](/watch/api/playback/get-playback-address). It is HLS. Safari plays that by itself; other browsers need a player such as hls.js.

## Uploads

A page can’t send recordings, except the church’s own web console. Use a tool on a computer, as in [Put a message on the TV](/watch/publish-a-message).

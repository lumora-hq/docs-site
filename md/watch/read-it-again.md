# Read it again cheaply

An app reads the catalogue often. When nothing has changed, the answer can be almost nothing.

## Send the tag back

The church, the catalogue, one message and search answer with an `ETag`. Keep it with the answer, and send it back next time:

```
GET /api/v1/churches/harbor-light/catalogue
If-None-Match: W/"1mY0aRQh2xFv5yq9o3cX6w"
```

If the answer would be the same, you get `304 Not Modified` with no body. What you have is current. Treat the tag as a word without meaning: compare it, don’t read it.

The tag changes exactly when the answer does. A service that goes live changes it, and so does a scheduled message whose time has come.

## How often to ask

The TV apps ask every half minute while a page that can change is on the screen. There is no `max-age`: a cache may keep an answer, but must ask before it uses it.

## Let your platform do it

- **Browsers** send the tag by themselves.
- **Apple’s `URLSession`** does too, with a `URLCache`. It only keeps answers smaller than about 5% of the cache, so give it tens of megabytes.
- **Android’s `HttpURLConnection`** needs `HttpResponseCache` installed. Without it, keep the answer and its tag yourself.

## One copy for each person

What a member gets can differ from what everyone gets. Keep answers apart by token, and throw them away when the person logs out.

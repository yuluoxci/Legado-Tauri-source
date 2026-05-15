# Legado Tauri API Reference

Complete API documentation for Legado Tauri book source development.

---

## HTTP APIs

### legado.http.get(url, headers?)

GET request, returns response text as string.

```javascript
var html = await legado.http.get('https://example.com/page');
var html = await legado.http.get('https://example.com/page', {
  'Referer': 'https://referrer.com'
});
```

### legado.http.post(url, body, headers?)

POST request with form body, returns response text.

```javascript
var result = await legado.http.post('https://example.com/search', 'keyword=test');
```

### legado.http.batchGet(urls)

Concurrent batch GET, returns `BatchResult[]`.

```javascript
var results = await legado.http.batchGet(['url1', 'url2']);
```

### legado.http.postBinary(url, base64Body)

Send binary POST data.

### legado.http.request(options)

Custom HTTP request with full options.

```javascript
var result = await legado.http.request({
  url: 'https://example.com',
  method: 'PUT',
  headers: { 'Content-Type': 'application/json' },
  body: JSON.stringify({ key: 'value' })
});
```

---

## DOM APIs

### legado.dom.parse(html)

Parse HTML string to document handle.

```javascript
var doc = legado.dom.parse(html);
```

### legado.dom.select(handle, selector)

Select first matching element.

```javascript
var el = legado.dom.select(doc, '#content');
```

### legado.dom.selectAll(handle, selector)

Select all matching elements, returns handle array.

```javascript
var els = legado.dom.selectAll(doc, '.chapter');
```

### legado.dom.text(el)

Get element text content.

```javascript
var text = legado.dom.text(el);
```

### legado.dom.html(el)

Get element innerHTML (preserves HTML tags).

```javascript
var html = legado.dom.html(el);
```

### legado.dom.attr(el, name)

Get element attribute value.

```javascript
var href = legado.dom.attr(el, 'href');
```

### legado.dom.remove(handle, selector)

Remove matched elements from document.

```javascript
legado.dom.remove(doc, '.ad, .banner, script');
```

### legado.dom.selectText(handle, selector)

Shortcut: get text of first matching element.

```javascript
var title = legado.dom.selectText(doc, 'h1.title');
```

### legado.dom.selectAllTexts(handle, selector)

Shortcut: get text array of all matches.

```javascript
var titles = legado.dom.selectAllTexts(doc, '.book-name');
```

### legado.dom.selectAllAttrs(handle, selector, attr)

Shortcut: get attribute values of all matches.

```javascript
var urls = legado.dom.selectAllAttrs(doc, '.chapter', 'href');
```

---

## Browser APIs (Dynamic Pages)

### legado.browser.run(url, script, options?)

Execute JavaScript in browser context for one-time page access.

```javascript
var title = legado.browser.run('https://example.com', 'return document.title');
var html = legado.browser.run('https://example.com', 'return document.body.innerHTML', {
  visible: false,
  waitUntil: 'networkidle0'
});
```

### legado.browser.acquire(id)

Create persistent browser session.

```javascript
var sessionId = legado.browser.acquire('main');
```

### legado.browser.navigate(sessionId, url)

Navigate browser to URL.

```javascript
legado.browser.navigate(sessionId, 'https://example.com');
```

### legado.browser.html(sessionId)

Get current page HTML.

```javascript
var html = legado.browser.html(sessionId);
```

### legado.browser.eval(sessionId, script)

Evaluate JavaScript in persistent session.

```javascript
var result = legado.browser.eval(sessionId, 'document.title');
```

### legado.browser.show(sessionId)

Show browser window.

```javascript
legado.browser.show(sessionId);
```

---

## Image APIs (Comics)

### legado.image.decode(base64Data)

Decode base64 image data.

```javascript
var img = legado.image.decode(base64Data);
```

### legado.image.encode(img, format)

Encode image to specified format.

```javascript
var result = legado.image.encode(img, 'jpg');
var result = legado.image.encode(img, 'png');
```

### legado.image.free(img)

Free image memory.

```javascript
legado.image.free(img);
```

---

## Crypto APIs

### legado.aesDecrypt(ciphertext, key, iv, mode)

AES decryption (Tauri: sync call, HarmonyOS: async).

```javascript
var decrypted = legado.aesDecrypt(ciphertext, key, iv, 'CBC');
var decrypted = legado.aesDecrypt(ciphertext, key, iv, 'ECB');
```

### legado.base64Decode(encoded)

Base64 decode.

```javascript
var decoded = legado.base64Decode(encoded);
```

### legado.base64Encode(data)

Base64 encode.

```javascript
var encoded = legado.base64Encode(data);
```

---

## Hash APIs

### legado.md5(data)

MD5 hash (sync in Tauri, async in HarmonyOS).

```javascript
var hash = legado.md5('string');
```

### legado.sha1(data)

SHA1 hash.

### legado.sha256(data)

SHA256 hash.

---

## Encoding APIs

### legado.urlEncodeCharset(str, charset)

Encode string with specified charset (for GBK sites).

```javascript
var encoded = legado.urlEncodeCharset('搜索词', 'GBK');
```

---

## Config APIs (Persistence)

### legado.config.write(namespace, key, value)

Write persistent config.

```javascript
legado.config.write('my-source', 'token', 'abc123');
legado.config.write('my-source', 'settings', JSON.stringify({ mode: 'auto' }));
```

### legado.config.read(namespace, key)

Read persistent config.

```javascript
var token = legado.config.read('my-source', 'token');
var settings = JSON.parse(legado.config.read('my-source', 'settings'));
```

---

## UI APIs

### legado.ui.emit(event, data)

Emit event to frontend.

```javascript
legado.ui.emit('progress', { current: 5, total: 10 });
```

---

## Utility APIs

### legado.log(message)

Log message to console.

```javascript
legado.log('Processing chapter: ' + chapterName);
legado.log('Error: ' + error.message);
```

---

## Video Content Formats

### Direct URL

```javascript
return 'https://example.com/video.m3u8';
```

### JSON with Options

```javascript
return JSON.stringify({
  url: 'https://example.com/index.m3u8',
  type: 'hls',
  headers: {
    'Referer': 'https://example.com'
  }
});
```

### Inline m3u8 Content

```javascript
var m3u8Text = await legado.http.get(chapterUrl);
var base = chapterUrl.substring(0, chapterUrl.lastIndexOf('/') + 1);
m3u8Text = m3u8Text.replace(/(?!#)(.+)/g, base + '$1');
return m3u8Text;
```

Or with JSON:

```javascript
return JSON.stringify({
  m3u8Content: m3u8Text,
  headers: { 'Referer': BASE }
});
```

---

## Type-Specific chapterContent Returns

| Type | Return Format | Example |
|------|--------------|---------|
| Novel | Plain text | `return content.trim();` |
| Comic | JSON array | `return JSON.stringify(['url1', 'url2']);` |
| Video | URL string | `return chapterUrl;` |
| Video | JSON object | `return JSON.stringify({url, type, headers});` |
| Video | m3u8 text | `return m3u8Text;` |

---

## Common CSS Selectors

### Book List Items
```css
.book-list .item, .novel-list li, .book-item, article.book
```

### Book Title
```css
.title, .book-title, h2 a, .name, [class*="title"]
```

### Book Author
```css
.author, .writer, [class*="author"]
```

### Book Cover
```css
.cover, .book-cover, img[data-src], .thumb img
```

### Chapter Links
```css
.chapter a, .list a, .toc a, [class*="chapter"] a
```

### Content Container
```css
#content, .content, .chapter-content, [class*="content"]
```

### Pagination
```css
.pagination, .page, .pages, [class*="page"]
```

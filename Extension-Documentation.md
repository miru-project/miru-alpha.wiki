# Miru Extension Documentation

Extensions in Miru allow users to write Javascript plugins to scrape and fetch media content from arbitrary websites and expose them via a standardized interface to the Miru application. This document details the extension API from both the frontend and the underlying Go engine.

## Overview
A Miru extension is a standalone Javascript file. The filename minus the extension must match the **package name** (e.g., `com.example.extension.js`). It runs in an isolated JS runtime (Goja) within the Miru backend and interacts with the Flutter frontend via gRPC.

There are two major Extension API versions: **V1** and **V2**.
- **V1**: Uses a class-based inheritance approach (`class extends Extension`).
- **V2**: Uses a global function-based approach for a cleaner syntax and native `async`/`await` support out of the box.

## Metadata
An extension must provide initialization metadata in the form of Javascript comments (`@decorator value`) at the top of the file.

```javascript
// ==MiruExtension==
// @name         Example Extension
// @version      v1.0.0
// @author       YourName
// @lang         en
// @license      MIT
// @icon         https://example.com/favicon.ico
// @package      com.example.extension
// @type         bangumi
// @webSite      https://example.com
// @description  A brief description of this extension.
// @apiVersion   2
// @tags         anime,english
// ==/MiruExtension==
```
- **@package**: Must exactly match the filename before `.js`.
- **@type**: Defines what media the extension serves: `bangumi` (videos), `manga` (images), or `fikushon` (novels/text).
- **@apiVersion**: Currently supports `1` or `2`. Version `2` is recommended.

## Defining the Extension

The way you structure your extension code depends on the `@apiVersion` specified in your metadata. The data returned by these methods remains the same across versions.

### V2 Interface (Global Functions, Recommended)

For V2 extensions (`@apiVersion 2`), you simply implement the following global async functions:

### 1. `load()`
Called when the extension is initialized or loaded. You can use this to register extension settings.
```javascript
async function load() {
    // Run an initialization code or register settings
}
```

### 2. `latest(page)`
Fetch the latest updates or items.
- **page**: `int` - The requested page number.
- **Returns**: `[{ title, url, cover, update, headers }]` - List of `ExtensionListItem`.

```javascript
async function latest(page) {
    const res = await Miru.request(`/latest?page=${page}`);
    return res.data.map(item => ({
        title: item.title,
        url: item.url,
        cover: item.image
    }));
}
```

### 3. `search(kw, page, filter)`
Search for items based on a keyword and filters.
- **kw**: `string` - Search keyword.
- **page**: `int` - Page number.
- **filter**: `object` - An object containing the current filter choices formatted as `{ <filter_id>: [<values>] }`.
- **Returns**: `[{ title, url, cover, update, headers }]`

### 4. `createFilter(filter)`
Provide options for a server-side rendered filter UI on the frontend. 
- **filter**: `object` - Contains the currently active filter selections. **Note:** This function is called dynamically *every time* the user interacts with the filter UI. This allows you to generate new filter options based on the user's previous filter selections!
- **Returns**: `<filter_id>: ExtensionFilter`
```javascript
async function createFilter(filter) {
    return {
        "genre": {
            title: "Genres",
            max: 1,
            min: 0,
            default: "action",
            options: {
                "action": "Action",
                "romance": "Romance"
            }
        }
    };
}
```

### 5. `detail(url)`
Fetch the details of a specific item, including the list of chapters/episodes.
- **url**: `string` - The exact URL or ID returned previously in `latest` or `search`.
- **Returns**: `ExtensionDetail`
```javascript
async function detail(url) {
    const data = await Miru.request(url);
    return {
        title: data.title,
        cover: data.cover,
        desc: data.description,
        episodes: [
            {
                title: "Season 1",
                urls: [
                    { name: "Episode 1", url: "/watch/1" },
                    { name: "Episode 2", url: "/watch/2" }
                ]
            }
        ]
    };
}
```

### 6. `watch(url)`
Gets the actual content (Video streams, Manga images, or Text chapters).
- **url**: `string` - URL from the `ExtensionEpisode`.
- **Returns**: Depends on `@type`:
  - `bangumi`: `{ type: "hls" | "mp4" | "torrent", url: string, subtitles: [{title, url, language}] }`
  - `manga`: `{ urls: [string], headers: { "Referer": "..." } }`
  - `fikushon`: `{ content: ["Paragraph 1", "Paragraph 2"], title: "Chapter 1", subtitle: "Subtitle" }`

**Note on Torrents & Magnets (`bangumi`):** If your extension returns a `torrent` type with a magnet or torrent URL, the Golang backend will automatically intercept the URL, start a background torrent client, and expose a local HTTP stream. This allows the frontend to stream torrent videos instantly!

```javascript
// Bangumi (HLS/MP4):
return {
    type: "mp4", // or "hls"
    url: "https://example.com/video.mp4",
    subtitles: [{ title: "English", language: "en", url: "..." }]
};

// Bangumi (Torrent / Magnet):
return {
    type: "torrent",
    url: "magnet:?xt=urn:btih:...",
    torrent: { /* Optional: Extra torrent metadata */ }
};

// Manga:
return {
    urls: ["https://example.com/img1.jpg", "https://example.com/img2.jpg"],
    headers: { "Referer": "https://example.com" }
};

// Fikushon (Novels):
return {
    title: "Chapter 1",
    subtitle: "The Beginning",
    content: ["Paragraph 1", "Paragraph 2"] 
};
```

### V1 Interface (Class-Based, Legacy)

For V1 extensions (`@apiVersion 1` or omitted), you must define a class that extends the base `Extension` class and implement the required methods on it.

```javascript
class MyExtension extends Extension {
    async load() { 
        // Run initialization code or register settings
    }
    
    async latest(page) { ... }
    async search(kw, page, filter) { ... }
    async createFilter(filter) { ... }
    async detail(url) { ... }
    async watch(url) { ... }
}
```

The method signatures and return types (e.g., `ExtensionDetail`, `ExtensionListItem`) are exactly the same as the V2 global functions shown above. However, they must be implemented as member methods of your class. Additional context variables like `this.webSite` are also accessible within the class.

## Utilities & Libraries
The Goja runtime injects several utilities directly into the Javascript context.

### Network Requests
The standard `fetch` API is globally available and fully supported in the JavaScript runtime. **Using `fetch` is highly recommended** for performing network requests, as it conforms to modern JavaScript standards and provides a familiar Promise-based interface.

```javascript
const response = await fetch("https://api.example.com/data");
const json = await response.json();
```

Alternatively, you can use the legacy `Miru` object:
- `Miru.request(url, options)`: Implicitly prepends the `@webSite` to your relative URLs.
- `Miru.rawRequest(url, options)`: Sends a request exactly as given, ignoring `@webSite`.

### Supported Packages
The environment natively provides several built-in NodeJS-like modules that can be imported out of the box using CommonJS `require()`.

1. **`linkedom`**: Used for parsing HTML/XML and interacting with a Document Object Model (DOM).
   ```javascript
   const { parseHTML } = require("linkedom");
   const { document } = parseHTML(`<html>...</html>`);
   const el = document.querySelector(".title");
   ```
2. **`crypto-js`**: A growing collection of standard and secure cryptographic algorithms implemented in JavaScript.
   ```javascript
   const crypto = require("crypto-js");
   const hash = crypto.SHA256("Message");
   ```
3. **`md5`**: A fast, reliable MD5 hash generator.
   ```javascript
   const md5 = require("md5");
   ```
4. **`jsencrypt`**: Used for RSA encryption and decryption.
   ```javascript
   const JSEncrypt = require("jsencrypt");
   ```
5. **`url`**: The NodeJS URL module for URL resolution and parsing.
   ```javascript
   const url = require("url");
   ```

## Settings API
Extensions can request configurations from the user which will appear beautifully in the Flutter settings view. 

Settings should be registered during the `load()` initialization phase.

```javascript
// Example using V1 Syntax
this.registerSetting({
    title: "Base URL",
    key: "comicextra",
    type: "input",
    description: "Homepage URL for ComicExtra",
    defaultValue: "https://comixextra.com",
});
```

Types of settings available to define are:
- `input` (type: 0): Text field
- `radio` (type: 1): Selection from options
- `toggle` (type: 2): Boolean toggle Switch

The stored settings can then be retrieved in your extension code (e.g., via `await this.getSetting("comicextra")` in V1). Settings defined via the backend are propagated using the `ExtensionSetting` protobuf object and stored persistently.

## Error Handling
If an error occurs inside your extension code (e.g., a network failure or a parsing error), the execution inside the Goja engine will immediately halt. The resulting exception massage is caught by the backend server, packaged in a gRPC error response, and displayed to the user natively in the Flutter frontend (e.g. via a Toast notification or an error state widget). 

You can manually trigger these UI errors from your extension at any time either by throwing a standard JS Error (`throw new Error("Invalid format")`), or using the built-in `throwError("Message")` utility function.

---


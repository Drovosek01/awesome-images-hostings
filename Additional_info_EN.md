Language: [Русский](Additional_info_RU.md) | English

## Additional information about services

Unfortunately, Markdown features do not allow you to adjust the width of cells and tables, and if you add all the additional information about each service to the comparison table, then it becomes too elongated in height, not beautiful and less easy to read.

Therefore, I decided to transfer the existing additional information to a separate file and add new information here as well.

For each service for which additional information will be added, you need to make the header `H3` so that you can access it via the anchor link.

You can also find out more information about the service if you visit the official pages, the official rules of the services, their FAQ, etc. yourself.

### imgur

- [API Info](https://api.imgur.com/)
- [API Docs](https://apidocs.imgur.com/)
- [Full supported fil types and size limits](https://apidocs.imgur.com/)
- Maximum PNG size = 5 MB, if the PNG file size is larger, it is automatically converted to JPG
- Information about the name of the original file can be obtained by clicking on the image in the account
- Links to the preview can be found by clicking on the picture in the account
- Links to the preview can be made by adding these characters in the direct link before the extension `s`/`b`/`t`/`m`/`l`/`h`
  - For example here original https://i.imgur.com/AoQ28wt.jpeg and thumbnails https://i.imgur.com/AoQ28wts.jpeg, https://i.imgur.com/AoQ28wtb.jpeg, https://i.imgur.com/AoQ28wtt.jpeg, https://i.imgur.com/AoQ28wtm.jpeg, https://i.imgur.com/AoQ28wtl.jpeg, https://i.imgur.com/AoQ28wth.jpeg
- Effective September 30, 2025 - Not available in the UK
  - [News on the official website](https://help.imgur.com/hc/en-us/articles/41592665292443-Imgur-access-in-the-United-Kingdom)
  - [News on a third-party resource](https://www.bleepingcomputer.com/news/technology/imgur-blocks-uk-users-after-data-watchdog-signals-possible-fine/)

### imageban

- [API Info](https://imageban.ru/api)
- [FAQ](https://imageban.ru/faq)

### fastpic

- Loading from the clipboard does not work on the old version of the site
- For large images by weight (more than 512 KB) and size (any side of the image is larger than 1.164 Megapixels), a direct link is not generated automatically (but can be obtained manually)

### imgbb

- [API Info](https://api.imgbb.com/)
- Preview links can only be obtained manually from embed codes
- The service has paid functions

### postimages

- The preview link can only be obtained manually from the embed codes
- The preview link is the same as a regular direct link
- The service has paid functions

### imgbox

- You can also get a preview link by replacing `images2` with `thumbs2` and `_t` with `_o`
  - For exapmle here original https://images2.imgbox.com/45/98/GjnpItqF_o.png and thumbnail https://thumbs2.imgbox.com/45/98/GjnpItqF_t.png
- The preview can only be square

### pixelvault

Agent-first image hosting on Cloudflare's edge. REST API + OpenAPI 3.1 + a remote MCP server (mcp.pixelvault.dev) for AI agents. Anonymous playground (no account, 2 MB, 1h). API-key auth for full features.

- [Docs](https://pixelvault.dev/docs)
- [API](https://api.pixelvault.dev/openapi.json)

### Mini-Tools.uk

Mini-Tools.uk Upload is a small free image hosting and image-to-link page for quick sharing. It lets a user upload an image and copy a direct image URL, Markdown image link, HTML image tag, or BBCode snippet.

The page supports PNG, JPEG, GIF, and WEBP images up to 5 MB. Anonymous temporary uploads can be kept for 1 day, 7 days, or 30 days; long-term storage requires an approved storage code. This makes it useful for GitHub README images, Markdown documentation, issue comments, forum posts, support tickets, product screenshots, and other cases where someone needs to upload an image and get a shareable URL.

### imagg

- Gives a direct link to the file itself (`https://i.imagg.cc/….png`), with no viewing page and no ads around the image
- Uploads without an account; the uploader picks how long the link works: 1 hour, 1 day, 7 days or 30 days. Links on the paid plans (Premium, Pro) are permanent
- iPhone HEIC photos are converted to JPG on upload
- GPS location and camera serial numbers are removed from photos by default, without re-encoding
- Free API with an API key from a free account, and a ready ShareX config: https://imagg.cc/api/
- Interface in 15 languages
- The service is run by the person submitting this entry

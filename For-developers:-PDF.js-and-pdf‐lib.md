Obsidian uses a _**customized**_ version of Mozilla PDF.js for their native PDF viewer. For this reason, you might end up just wasting your time if you search around the code in the original PDF.js repository to find out what's happening behind the scenes.

## `item.chars` & `page.getTextContent({ includeChars: true })`

One of the most important differences between the Obsidian version and the original is the `includeChars` option for [`getTextContent`](https://github.com/mozilla/pdf.js/blob/a83a8d7e4feb0d35b4286475c10ad10ba114a6f5/src/display/api.js#L1616) and the `chars` property of text content items, which are unique to the Obsidian version.

By calling `PDFDocumentProxy.getTextContent()` with `includeChars: true`, you can get character-level bounding boxes as `item.chars`, where `item` is a text content item.

## `pageView.textLayer.textContentItems`


- [How Obsidian loads PDF files](https://github.com/RyotaUshio/obsidian-pdf-plus/wiki/For-developers:-How-Obsidian-loads-PDF-files)
- [Two PDF-related JavaScript libraries: PDF.js and pdf-lib](https://github.com/RyotaUshio/obsidian-pdf-plus/wiki/For-developers:-PDF.js-and-pdf%E2%80%90lib)

---

PDF++ exposes the plugin (`PDFPlus`) instance as the `pdfPlus` global variable.
You can access various functions from `pdfPlus.lib`. Its methods include:

- `getPDFDocument`: get the reference to PDF.js's `PDFDocumentProxy` object
- `getPage`: get the reference to PDF.js's `PDFPageProxy` object
- `getPDFView`: get Obsidian's native PDF view
- `getPDFViewerComponent`: get `PDFViewerComponent` instance (see [typings.d.ts](https://github.com/RyotaUshio/obsidian-pdf-plus/blob/main/src/typings.d.ts))
- `getPDFViewerChild`: get `PDFViewerChild` instance (see [typings.d.ts](https://github.com/RyotaUshio/obsidian-pdf-plus/blob/main/src/typings.d.ts))
- `getObsidianViewer`: get `ObsidianViewer` instance (see [typings.d.ts](https://github.com/RyotaUshio/obsidian-pdf-plus/blob/main/src/typings.d.ts))
- `getPDFViewer`: get `PDFViewer` instance (see [typings.d.ts](https://github.com/RyotaUshio/obsidian-pdf-plus/blob/main/src/typings.d.ts))
- `getToolbar`: get `PDFToolbar` instance (see [typings.d.ts](https://github.com/RyotaUshio/obsidian-pdf-plus/blob/main/src/typings.d.ts))

## Tips

### Listen to PDF context menus

You can listen to the `pdf-menu` workspace event to add your own custom menu item to the PDF++'s custom context menu that pops up when you right-click in a PDF viewer.

```ts
on(name: "pdf-menu", callback: (menu: Menu, data: { pageNumber: number, selection: text, annot?: AnnotationElement }) => any): EventRef;
```

### Get PDF.js `AnnotationElement` instance from a page number & an annotation ID

```js
// in the dev console
const pageNumber = 2 // 1-based
const annotationId = '1251R' // the string you get when copying a link to the annotation
const annot = pdfPlus.lib.getPDFViewerChild().getPage(pageNumber).annotationLayer.annotationLayer.getAnnotation(annotationId);
console.log(annot)
console.log(annot.data)
```

## Resources

- The PDF specification ([PDF 1.7](https://opensource.adobe.com/dc-acrobat-sdk-docs/pdfstandards/PDF32000_2008.pdf), [PDF 2.0](https://pdfa.org/sponsored-standards)).
- [pdfAnnotate](https://github.com/highkite/pdfAnnotate)'s README is a great resource for how PDFs work. Especially, [it mentions an error in the PDF specification](https://github.com/highkite/pdfAnnotate?tab=readme-ov-file#quadpoints), which was very helpful.
- Mozilla PDF.js's recommendations: https://github.com/mozilla/pdf.js?tab=readme-ov-file#learning
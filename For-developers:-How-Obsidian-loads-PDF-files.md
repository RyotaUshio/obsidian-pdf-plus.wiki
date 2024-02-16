## Workspace-level

First, I will explain what happens when Obsidian opens a file in general, not limited to PDFs.

([What's a workspace?](https://docs.obsidian.md/Plugins/User+interface/Workspace#Inspect%20the%20workspace))

When Obsidian tries to open a file, first a [`WorkspaceLeaf`](https://docs.obsidian.md/Reference/TypeScript+API/WorkspaceLeaf)'s [`openFile` method](https://docs.obsidian.md/Reference/TypeScript+API/WorkspaceLeaf/openFile) is called.
In turn, it triggers [`WorkspaceLeaf.prototype.setViewState`](https://docs.obsidian.md/Reference/TypeScript+API/WorkspaceLeaf/setViewState).

In `setViewState`, Obsidian identifies which [view](https://docs.obsidian.md/Reference/TypeScript+API/View) type to use to open the file.
For example, `PDFView` is selected for PDF files.

> [!NOTE]
> `PDFView` is not included in the public API. See [typings.d.ts](https://github.com/RyotaUshio/obsidian-pdf-plus/blob/main/src/typings.d.ts) to see what it looks like.

Then, Obsidian instantiates a view object of the type and calls its `open` method (undocumented), which in turn calls the [`load`](https://docs.obsidian.md/Reference/TypeScript+API/Component/load) method.
At this point, the file is not opened in that view. After that, the view's [`setState`](https://docs.obsidian.md/Reference/TypeScript+API/FileView/setState) method is triggered, in which `loadFile` (undocumented) is executed in the case of [`FileView`](https://docs.obsidian.md/Reference/TypeScript+API/FileView)s.

## PDF-specific processes

Next, I will describe the processes specific to PDF files.

### class PDFView extends [EditableFileView](https://docs.obsidian.md/Reference/TypeScript+API/TextFileView)

#### [`onload`](https://docs.obsidian.md/Reference/TypeScript+API/Component/onload)

Registers a `vault.on("modify", ...)` event handler, which calls the `onLoadFile` method of the associated `PDFViewerComponent`.

#### [`onLoadFile`](https://docs.obsidian.md/Reference/TypeScript+API/FileView/onLoadFile)

Calls the `loadFile` method of the associated `PDFViewerComponent`.

### class PDFViewerComponent extends [Component](https://docs.obsidian.md/Reference/TypeScript+API/Component)

#### [`onload`](https://docs.obsidian.md/Reference/TypeScript+API/Component/onload)

Creates a `PDFViewerChild` object and calls its `load` method.

#### `loadFile`

Calls the `loadFile` method of the `child: PDFViewerChild`.

### class PDFViewerChild

Wraps PDF.js viewer and bridges between PDF.js and Obsidian.








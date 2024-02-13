## Make the backlinks pane look like [ZotLit's annotation view](https://zotlit.aidenlx.top/getting-started/basic-usage/annotation-view)

You can combine

- [Better Search Views](https://github.com/ivan-lednev/better-search-views)
- PDF++'s [backlink pane filtering by pane](https://github.com/RyotaUshio/obsidian-pdf-plus/tree/main?tab=readme-ov-file#filter-backlinks-by-page)
- PDF++ callouts

to transform the backlinks pane into an easy-to-see annotation view like that of ZotLit.

(Example PDF: [R. van Handel. APC 550: Probability in high dimension. Lecture Notes. Princeton University, 21:2016, 2016.](https://web.math.princeton.edu/~rvan/APC550.pdf))

1. Select a range of text that you want to add a comment.
  
<img width="1552" alt="image" src="https://github.com/RyotaUshio/obsidian-pdf-plus/assets/72342591/04f84735-b721-4c62-bcab-330fed49ef1c">


2. Copy a link to the selection with the following copy template (this is included as one of the default templates in the latest version ("Quote in callout"), but the users from the older versions will have to manually add it):
   ```
   > [!{{calloutType}}|{{colorName}}] {{linkWithDisplay}}
   > > {{text}}
   > 
   > 
   ```

3. Now, paste it to a markdown file, and add your own comment in the callout, like so

<img width="801" alt="image" src="https://github.com/RyotaUshio/obsidian-pdf-plus/assets/72342591/c2236cc0-8f4c-485c-97d8-8ce3aaa34315">


4. Then, the backlink pane will look like this:
<img width="1552" alt="image" src="https://github.com/RyotaUshio/obsidian-pdf-plus/assets/72342591/562ede4f-eb85-4d4d-8355-34a092f9c88d">


It is essential to wrap both the link and your comment with a callout (or blockquote); it makes it possible to render them in a single backlink view item at the same time.




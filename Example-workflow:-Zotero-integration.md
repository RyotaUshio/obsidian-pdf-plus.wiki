[My Template](https://gist.github.com/RyotaUshio/ca6eae6b830e11a71b8fa101d5f05d67) (note: I'm using the ZotFile addon)

You can ignore all the properties but `PDF` and `citet`.

Title template: `Literature notes/{% set n_authors = 0 -%}{%- for creator in creators -%}{%- if creator.creatorType == "author" -%}{%- set n_authors = n_authors + 1 -%}{%- endif -%}{%- endfor -%}{%- if n_authors == 1-%}{%- set authorString = creators[0].lastName -%}{%- elif n_authors == 2 -%}{%- set authorString = creators[0].lastName + " & " + creators[1].lastName -%}{%- else -%}{%- set authorString = creators[0].lastName + " et al." -%}{%- endif -%}{{title}} ({{authorString}}, {{date | format("YYYY")}})/{{title}} ({{authorString}}, {{date | format("YYYY")}}).md`

Then I set up PDF++'s display text format like this:

<img width="764" alt="image" src="https://github.com/RyotaUshio/obsidian-pdf-plus/assets/72342591/9af32ab4-4a25-4bec-85e2-39cbd909b75b">

with the `PDF`　property set here:

<img width="780" alt="image" src="https://github.com/RyotaUshio/obsidian-pdf-plus/assets/72342591/dd3ed15c-c4ea-47f1-b5c9-21fef7523209">

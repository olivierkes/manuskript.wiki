# Extra Import/Export Formats
:warning: Manuskript relies a lot on **pandoc** to export projects. Install [pandoc](https://pandoc.org/installing.html) for more export document formats such as ePub, OpenDocument (LibreOffice), and DocX (MS Word). See the whole list below. 

# Acces to Import / Export windows

Launch **Import** with `File > Import…` or `F7` and **Export** with `File > Compile` or `F6`:

![image](https://user-images.githubusercontent.com/1192933/32514513-824913d0-c3fd-11e7-9a9e-f79a846d19a8.png)

# Overview of actual import/export support

As of now, manuskript, can import and export in the following formats:

| Format | Import | Notes | Export | Notes |
| :---       | :---:   |  :---   |     :---:      | :--- |
| Plain text | :x:  |   | :white_check_mark:  | Internal & Pandoc |
| Markdown |  :white_check_mark:  |  WIP ([#200](https://github.com/olivierkes/manuskript/issues/200))  | :white_check_mark:  | Internal & Pandoc |
| LaTeX |  :white_check_mark:  |  WIP ([#200](https://github.com/olivierkes/manuskript/issues/200))  | :white_check_mark:  | Pandoc |
| HTML |  :white_check_mark:  |  WIP ([#200](https://github.com/olivierkes/manuskript/issues/200))  | :white_check_mark:  | Internal [1] &Pandoc |
| ePub | :white_check_mark:   |  WIP ([#200](https://github.com/olivierkes/manuskript/issues/200))  |  :white_check_mark: | Pandoc |
| OpenDocument |  :white_check_mark:  |  WIP ([#200](https://github.com/olivierkes/manuskript/issues/200))  | :white_check_mark:  | Pandoc |
| DocX |  :white_check_mark:  |  WIP ([#200](https://github.com/olivierkes/manuskript/issues/200))  | :white_check_mark:  | Pandoc |
| PDF |  :x:   |   |  :white_check_mark: | Pandoc & LaTeX |
| reST | :white_check_mark:    |  WIP ([#200](https://github.com/olivierkes/manuskript/issues/200)) | :white_check_mark:    | Pandoc |
| OPML |  :white_check_mark:   | WIP ([#200](https://github.com/olivierkes/manuskript/issues/200))  | :white_check_mark:  | Pandoc |
| Fountain |  :x:   | What would import look like?  | :x:  | How to export, and to what? |

[1]: Available if `python3-markdown` installed.

**Import:** 

- It's theoretically possible to import all of the above using pandoc. This will probably be supported in manuskript 0.6.0.
- You can test the current develop progress on branch [`feature/importers`](https://github.com/olivierkes/manuskript/tree/feature/importers)
- Other formats possibly imported through pandoc: `commonmark`, `docbook`, `haddock`, `json`, `mediawiki`, `org`, `t2t`, `textile`, `twiki`

**Export:**

- Other formats easily exported through pandoc: `asciidoc`, `beamer`, `commonmark`, `context`, `docbook`, `docbook5`, `dokuwiki`, `dzslides`, `fb2`, `haddock`, `icml`, `json`, `man`, `mediawiki`, `native`, `org`, `plain`, `revealjs`, `rtf`, `s5`, `slideous`, `slidy`, `tei`, `texinfo`, `textile`, `zimwiki`

# Highlighters

Highlighting formats only on the surface, it only helps to write, but is not saved in the document. Right now, manuskript supports only markdown highlighter.

| Format | Highlighter | Notes |
| :---       | :---:   |  :---   |
| Plain text | :x:  | Should it be possible to disable highlighting?  |
| Markdown |  :white_check_mark:  | Default. And not very performant, could be improved. Using [noteflow](https://github.com/olivierkes/noteflow)'s?   |
| Fountain |  :x:  | Could ~easily be implemented. But how to export?  |



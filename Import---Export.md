# Overview of actual import/export support

As of now, manuskript, can import and export in the following formats:

| Format | Import | Notes | Export | Notes |
| :---       | :---:   |  :---   |     :---:      | :--- |
| Plain text | :x:  |   | :white_check_mark:  | Internal & Pandoc |
| Markdown |  :x:  |    | :white_check_mark:  | Internal & Pandoc |
| LaTeX |  :x:  |    | :white_check_mark:  | Pandoc |
| HTML |  :x:  |    | :white_check_mark:  | Pandoc |
| ePub | :x:   |    |  :white_check_mark: | Pandoc |
| OpenDocument |  :x:  |    | :white_check_mark:  | Pandoc |
| DocX |  :x:  |    | :white_check_mark:  | Pandoc |
| PDF |  :x:   |   |  :white_check_mark: | Pandoc & LaTeX |
| reST | :x:    |   | :white_check_mark:    | Pandoc |
| OPML |  :white_check_mark:   | WIP ([#PR 192](https://github.com/olivierkes/manuskript/pull/192))  | :white_check_mark:  | Pandoc |

Import: It's theoretically possible to import all of the above using pandoc. This will probably be supported in manuskript 0.6.0.

# Highlighters

Highlighting formats only on the surface, it only helps to write, but is not saved in the document. Right now, manuskript supports only markdown highlighter.

| Format | Highlighter | Notes |
| :---       | :---:   |  :---   |
| Plain text | :x:  | Should it be possible to disable highlighting?  |
| Markdown |  :white_check_mark:  | Default. And not very performant, could be improved. Using [noteflow](https://github.com/olivierkes/noteflow)'s?   |
| Fountain |  :x:  | Could ~easily be implemented. But how to export?  |



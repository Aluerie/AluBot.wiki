<!-- markdownlint-disable MD041 -->

Just some glossary so that I try to keep consistent terminology across the project since many discord.py related denominations can be described by multiple terms. This might help readers of the repository to navigate it.

## Terminology, short-words and abbreviations

* **prefix command / ctx command**

    Text/prefix command. Such command is getting invoked via typing a chat message like `$sync`, those commands are usually made with `@commands.command` decorators. I deprecated hybrid commands, so within this project "ctx command" is equal to a "prefix command".

    Prefix commands are currently only to be used for administrative purposes, i.e. the mentioned `$sync`

* **app command**

    Slash/context menu command. These take `interaction` of type `discord.Interaction` as their context-argument and usually are made with `@app_commands.command`.

* **context menu**

    In discord.py docs it's called `app_commands.ContextMenu`, so we have to suffer with this. It's a bit weird since `Context` refers to `commands.Context`, but it's fine.

* **community**

    The discord server for my (Aluerie's) community. It's just a small server for friends of mine. Some features of the bot are specifically designed for it.

* **hideout**

    My private one-person discord server. Again, some bot features are specifically designed for it.

## Chosen PIL notations

We might go back to full words in pillow but specifically in pillow it feels right to use short notations with index-like underline notations, i.e. "facet_h" where h represents "height".

* **x, y, u, v**

    Notation for the `(top_left_x, top_left_y, bottom_right_x, bottom_right_y)` tuple. Simple 4 letters is just nicer to look at. I.e. `picture_u` means coordinate for its `bottom_right_x` than writing down the full `picture_bottom_right_x` notation.

* **h, w**

    Notation for height, width, i.e. `picture_w` means picture width.

* **p**

    Padding, i.e. `picture_p` means padding of the picture.

* **canvas**

    Similarly to IRL canvas - it's just a drawing board for us (the artist :o). Practically, it's the most background layer, on which we draw/paste all the other images, text, geometry, etc. Pretty much like `Canvas` from `tkinter`.

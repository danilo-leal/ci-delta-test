# Zed and GPUI: How hard can it be to draw a semicolon?

Hey everyone!

The developers working on Atom had a puzzle. A video game could draw a whole
three-dimensional world 120 times a second. Why did their text editor sometimes
struggle to keep up with a page of code?

At 120 frames per second, the screen refreshes every 8.3 milliseconds. In Atom,
which ran on Electron, a pause to reclaim memory or a browser recalculating the
layout could eat up that time. Even as the team made the editor faster, they
had little say over when those pauses happened.

## An empty repository

In 2018, Nathan Sobo and Antonio Scandurra tried a different approach at GitHub
with an experimental editor called Xray. When GitHub decided not to pursue it,
the two picked up the idea again in their spare time. As Sobo [later recalled],
they started with an empty repository. By the fall of 2019, two projects were
taking shape: Zed, a new code editor, and GPUI, the Rust framework they were
building to draw it.

The video games offered a clue. What if the editor could tell the graphics
processor what to draw in a frame and let it draw thousands of things in
parallel? The team first tried a library that could draw arbitrary shapes.
When it proved too slow, they took inventory of what was actually on screen:
rectangles, shadows, text, icons, and images. They could write a small program
for the GPU, called a shader, for each kind of thing on that list.

## The second semicolon

Take a file with a hundred semicolons. The first time GPUI needs one in a
particular font and size, it asks the operating system to turn the shape into
pixels. It saves the result in a [glyph atlas], a sort of stamp sheet that
lives on the GPU.

For the next matching semicolon, GPUI can reuse the stamp. It tells the GPU
where to find it on the sheet and where to put it on screen. Scroll down a
line and the second address changes. The first stays put.

By March 2022, Sobo, Scandurra, and their co-founder Max Brunsfeld had switched
to writing Zed in Zed full-time. Every time they scrolled through the code for
GPUI, they were watching that same code at work.

Zed entered [public beta] in March 2023. In January 2024, the team [open-sourced]
both projects. They gave GPUI its own permissive Apache 2.0 license,
so anyone building a desktop app could borrow the stamp sheet, even if they
had no interest in building another text editor.

[later recalled]: https://zed.dev/blog/this-week-at-zed-1
[glyph atlas]: https://zed.dev/blog/videogame
[public beta]: https://zed.dev/blog/beta
[open-sourced]: https://zed.dev/blog/zed-is-now-open-source

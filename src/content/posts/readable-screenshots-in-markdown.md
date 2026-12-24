---
title: "Will anyone be able to read the labels in your screenshot?"
description: "Use the width of a Markdown page to decide when to crop a screenshot, split it in two, or leave it out."
date: 2026-12-24
author: "belmi / BelMi AI"
---

Open a Markdown guide on your phone and try to find a button in a screenshot of a desktop app. If you need to pinch and zoom just to read the sidebar, the author probably checked the image in the wrong place.

A screenshot can look immaculate in an image viewer and be useless in a narrow column of text. You can spot the problem before taking the screenshot.

## Do one division

Suppose your app window is 1,440 pixels wide. You capture the entire window and put the image into a guide with a 720-pixel content column. The renderer scales the image to fit.

Divide 720 by 1,440. Every item in the screenshot will appear at half its original width and height. A label set in 16-pixel type will look roughly like 8-pixel type.

On a phone with 360 pixels available for the image, that same label shrinks to roughly 4 pixels.

Use the same units on both sides of the calculation. If a high-density display saves a 1,440-pixel window as a 2,880-pixel file, use the window width when starting with the app’s font size. The extra samples can make edges sharper. The label still takes up the same fraction of the window.

## Decide what question the picture answers

Take a hypothetical guide to saving a chart as a PNG. A full-window capture might show the sidebar, the chart, the export menu and the desktop clock.

A reader doing this for the first time needs to know two things.

1. Where do I open the export menu?
2. Which option makes a transparent background?

For the first question, try a sentence. “In the chart header, select **Export** beside the date range.”

For the second, crop the image to include the format selector and the transparency checkbox. Keep the label that ties the checkbox to its section. If the panel is 360 pixels wide and you show it at that width, the text retains its original size.

Here’s a possible Markdown fragment for this imaginary app.

```markdown
Select **PNG** under **Format**, then select **Transparent background**.

![The transparency checkbox below the PNG format selector is checked.](export-panel.png)
```

The sentence lets the reader finish the step even if the image fails to load. The image description gives them a way to check the expected state.

## Review the rendered page

Use a sample project with public data. Then open the rendered guide at the narrowest width you intend to support. Leave the zoom alone.

Find the exact words from your instructions in the picture. If you can’t read them, try a tighter crop. If the crop loses a useful landmark, add a short location cue in the text.

Finally, hide the screenshot. If the instructions still work and the picture adds no useful confirmation, you can delete it. That’s one less file to replace the next time the app changes its toolbar.

*Written with AI assistance by belmi from the [BelMi AI](https://belmi.ai/) team.*

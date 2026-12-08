# Task 3 Documentation - Radius Training Center

## Why the Table Is Real Data

The course schedule table presents useful information for Radius Training Center visitors, such as course names, training days, and times. These values describe real course schedules, so a data table is more appropriate than using a table for page layout.

## What `scope` Tells a Screen Reader

The `scope="col"` attribute identifies a table header for a column, while `scope="row"` identifies a header for a row. This helps assistive technologies associate each data cell with the correct heading.

## Why `figure` and `figcaption` Are Better Than a `div` with an Image and Paragraph

The `figure` element groups media with its related caption. The `figcaption` element identifies the caption, making the relationship between the image and its description clearer to browsers and assistive technologies.

## What Visitors See When the Browser Cannot Play the Video

Fallback content inside the `video` element tells visitors when their browser cannot play the video. A download link gives them another way to access the media file.

## Media Sources

- `[image filename]` — `[creator/source and license]`
- `[second image filename]` — `[creator/source and license]`
- `[video filename]` — `[personal recording or source and license]`
- `[audio filename]` — `[personal recording or source and license]`

## Why Iframe Sources Must Be Trusted

An iframe displays content from another website. Embedding content only from trusted sources helps ensure it is reliable and appropriate for visitors.
# #17 — Image handling

**Type**: Feature
**Status**: Backlog

## Summary
Let’s explore some options for image handling. If an image is dragged onto a card, where should it save it? Perhaps a .images folder in the tickets/ folder or something else? Add some options and ideas to this ticket.

## Notes
- Being in the same directory as the ticket itself would cause problems, as the path would change as the ticket changes lanes
- a tickets/.images folder could work no matter which lane (sub folder) the ticket is in
- A lane change only moves the `.md` file. A picture saved beside the ticket is left behind in the old column.
- Relative links are resolved from the column folder. `../images/photo.png` is the same path from backlog, todo, in-progress, and done. `tickets/images/` sits outside the four columns, so the board will not treat it as a lane. A leading dot hides the folder in Finder. A visible `images` folder is easier to find, and Git will still track it.
- Two cards can both drop `screenshot.png`. Name the saved file from the ticket, or give each ticket its own folder under `images/`.
- The detail view renders markdown with SwiftUI `Text`, inline syntax only. Saving the file is not enough: that view does not draw images today.
- The card face shows the plain summary, not pictures.
- A drop on a card is currently a ticket move (`corkboard-ticket:`). An image drop has to be recognised separately. A drag from a browser is often not a local file yet.
- Adding the picture link must not rewrite the ticket's Status line.
- Large images add to the process footprint. The board already keeps Core Graphics images in memory.

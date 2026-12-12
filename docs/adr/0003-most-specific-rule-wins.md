# The most specific rule wins; rules have no order

When several rules match a description, the winner is chosen automatically: the strongest operator first (`equals` > `startsWith` / `endsWith` > `contains`), then the longer pattern, then the older rule. There is no priority column and no manual ordering, so the user never has to manage a rule list's order, and adding a narrow rule ("Albert Heijn to go" → Food) can't be hidden by an older, broader one.

## Considered Options

- **Priority column / drag-to-reorder**: dropped. It puts the burden on the user, and a wrong order silently miscategorises. It could come back if specificity ever turns out to be too limited.
- **Regex patterns**: rejected. They are too hard to write on a phone, and their specificity can't be compared.

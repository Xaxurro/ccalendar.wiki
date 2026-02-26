To make each event more visually appealing you can add tags to them, currently we support the following tags:
- `bold`
- `italic`
- `underline`
- `blink`
    Note: Not supported in every terminal
- `inverse`
- `strike`
- `color=<colorName>`
    Note: Has to be a declared color inside `$CALENDAR_DIRECTORY/colors`
- `label=<labelName>`

To apply a tag you need to add them like this (Separated by whitespace)
`31 12 * [bold italic color=red label=important] New Year!`

This will output as:
`31 12 2026 New Year!`

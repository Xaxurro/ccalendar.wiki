# Welcome to `ccalendar`!

# Important files:
- `$CALENDAR_DIRECTORY` -> Main directory where `ccalendar` will search for `.cldr` files
- `$CALENDAR_DIRECTORY/colors` -> File where colors are defined
- `$CALENDAR_DIRECTORY/tags` -> File where tag groups are defined (Not Implemented Yet)

# How to use
1. Make any `.cldr` files under `$CALENDAR_DIRECTORY`, comments are defined by start the line with `//`
2. Define an event
3. Run `ccalendar`

# How do I define an Event?
An `Event` is a single line (inside any `.cldr` file under `$CALENDAR_DIRECTORY`) that follows this format:
`<day> <month> <year> [tags] description`

You can replace `<day> <month> <year>` with a `Rule`.
A `Rule` checks that an `Event` is valid within a `query`

Check all the types of `Rule`s [here](https://github.com/Xaxurro/ccalendar/wiki/Rules)

# How do I change the colors?
Edit the file `$CALENDAR_DIRECTORY/colors` following the syntax:
- `colorName #E01b24` for hex
- `colorName 224 27 36` for rgb
A `Rule` checks that an `Event` is valid within a `query`
These are all the types of `Rules`:
## Rule `Fixed`
Checks for a `Fixed` value
Example:
`26 02 2026 Publish "ccalendar"`

Dates where this would be valid:
```
26 of February of 2026
```

Valid for: Day, Month, Year

## Rule `Fixed Range`
This rule will check if the date queried is in between the given dates (Inclusive)
Example:
`03 12 2025 - 2 03 2026 Summer Break`

Dates where this would be valid:
```
3 of December of 2025
26 of February of 2026
2 of March of 2026
```

Note: The first fate has to be before the second one

## Rule `Dynamic Range`
This rule will check if the date queried is in between the given values (Inclusive)
Example:
`10 3 2026-2030 Anual Meeting`

Dates where this would be valid:
```
10 of March of 2026
10 of March of 2029
10 of March of 2030
```

Valid for: Day, Month, Year

Note: The first value has to be before the second one

## Rule `Wildcard`
This rule will always be valid on the given field
Example:
`31 * * Get Paid`

Dates where this would be valid:
```
31 of March of 2026
30 of June of 2028
29 of February of 2032
```

Valid for: Day, Month, Year

Note: On year, you can add a starting year, where you can add a special character (`\Y`) to replace with the differences in years

Example:
`08 11 2002* My birthday n°\Y`

Output when querying:
`08 11 2026 My Birthday n°24`

## Rule `Day of Week`
This Rule will check if the date is on certain day of the week, the values are:
- `#0` : Sunday
- `#1` : Monday
- `#2` : Tuesday
- `#3` : Wednesday
...
- `#7` : Sunday

Example:
`#6 * * Go to run`

Dates where this would be valid:
```
Every single Saturday of every single Month of every single Year
```

## Rule `List`
This is a collection of rules, if **any** of them are valid, the whole collection is valid

Example:
`#3 {4 5} 2026 New "The Boys: Season 5" Episode`

Dates where this would be valid:
```
Every Wednesday of April and May of 2026
```

Note: They do not have to be the same type of rule

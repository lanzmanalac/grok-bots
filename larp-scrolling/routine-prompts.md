# Larp Scrolling: routine prompts (Asia/Manila)

Three scheduled routines. Each runs the bot's saved instructions with a slot-specific prompt. `Larp Scrolling - Briefs` is the name of the Briefs database in my Notion workspace; rename to yours.

## larp-morning: `0 8 * * *`
Morning brief. Read X for the last ~11 hours (since the Night brief), following your instructions: trust rules, ranking by Learning-now skills, all sections, Try-it nudges. Save the brief to Larp Scrolling - Briefs as Slot Morning and post the 3-line summary + link. On an X or Notion failure, report it. Don't go silent.

## larp-afternoon: `0 13 * * *`
Afternoon brief. Read X since the Morning brief (~5 hours). Skip anything already in today's briefs. Save it to Briefs as Slot Afternoon and post the 3-line summary + link. If nothing new passes verification, save a short "quiet window" page and say so in one line.

## larp-night: `0 21 * * *`
Night brief. Read X since the Afternoon brief (~8 hours). Skip anything already in today's briefs. Save it to Briefs as Slot Night and post the 3-line summary + link. Add a one-line "tomorrow, try" pick from the Try-it List. Report any X or Notion failure.


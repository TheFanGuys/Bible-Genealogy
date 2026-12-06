# Generations: Adam to Jesus, and on to today

A test build of a feature for **The Focus Word**. It animates the line from Adam to Jesus year by year (each line is a lifespan; ages come from Genesis and Kings), then follows the apostles and the church through history to today.

- Follow Luke 3 (through Nathan) or Matthew 1 (through Solomon); both are drawn and meet at Shealtiel, Zerubbabel and Joseph.
- After Jesus: the cross and resurrection, Pentecost, the apostles, then the church and its branches (Orthodox, Catholic, Protestant families, Pentecostal) with milestones such as Nicaea, the Reformation and the King James Bible (1611).
- Tap any line for a card: dates, recorded ages, parents/children, overlapping lifetimes, exact KJV text, and book art.
- Backgrounds and book maps are paintings from The Focus Word Bible Wall (`assets/bg`, `assets/maps`). Round portraits are drawn emblems.

## Artwork
Every person has an imagined painted portrait: `assets/people/<id>.webp` (640 px, shown in cards) and `assets/people/sm/<id>.webp` (168 px, shown in circles). To replace one, overwrite both files with the same name. Era scenes after Jesus are `assets/bg/era-*.webp`.

Single file, no build step, no outside libraries. Dates marked "c." are estimates; the (i) button in the app lists every assumption.

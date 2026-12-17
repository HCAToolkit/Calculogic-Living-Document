# Diagrams

## Where a decision lives, and where shipped behavior is checked

![Three layers: the Google Docs as personal baselines, the Living Document repo where design decisions live, and the product repos where shipped behavior is checked](where-decisions-live.svg)

- **Google Docs:** personal baselines. They seeded this repo and are not edited from here.
- **This repo:** the professional design record. Decisions live here and can be reverted through Git.
- **Product repos:** the code, tests and implemented docs. They are the authority on what actually ships, and a living doc that has fallen behind gets a status note.

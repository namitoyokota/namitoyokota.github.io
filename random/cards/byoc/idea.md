# Idea

## Problem

- We need to store user’s players they collect, sets, then specific cards from that set.
- Way to get live comp - connect with eBay and Card Ladder (custom search).
- Way to save search queries for different platforms - eBay, Yahoo Auctions, Fanatics Collect,  Alt, Goldin, etc.
- Way to store how many cards you own and its total worth - able to select raw, graded with PSA, etc.
- Way to expose your collection to the public and connect - [imagine a photographer’s portfolio](https://photos.namitoyokota.com/).

## Solution

- [bringyourowncards.com](https://www.namecheap.com/domains/registration/results/?domain=bringyourowncards.com) - website, not a mobile app.

## Next steps

- Write a technical design document using [this template](https://learn.microsoft.com/en-us/dynamics365/guidance/patterns/create-functional-technical-design-document).
- Validate the idea with the community - Bryce, Japanese baseball discord, etc.
- Claude Code (or Cursor) - we want to get this out to the market ASAP.
- Make a plan to work on this project - every Saturday?

## Technologies

- React - most widely used, biggest community.
- Tailwind - easy to manage and maintain, able to build responsive UI quickly.
- Shadcn - accessible and clean UX, we own the code, and easy to integrate.
- Google Sheets Database - each user can manage their own, but potential for corrupt data.
- Free - application to solve my own problems, only cost is APIs and Database.

## Future opportunities

- Way to add reviews for other collectors to gain trust - need proof of transactions to give feedback.
- A collection of small but very useful tools to make collecting cards easier - [daily.dev](https://youtu.be/Oso6dYXw5lc?si=5IZgHh4ClBCHELCW) as inspiration.
    - Create a Chrome extension to go alongside the website to add data to BYOC quickly.
    - Dynamically set eBay bidding times as timers - imagine Apple’s default reminder app with urgency turned on.
    - Navigate to PSA, CGC, SGC, etc certification directly from the eBay listing.
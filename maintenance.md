# Maintenance

How to check these filter lists every couple of months. There's nothing to build, so it's mostly looking at each site with the lists on.

Last checked: not yet

## What can go stale

* The page layout of every site, which all the rules depend on. When a site renames an element, the list for it stops hiding things. YouTube, Google and X change most often.
* New Reddit puts each post in an `article` with a `shreddit-post` inside, and the name is in `subreddit-prefixed-name`. Old Reddit uses `.thing` with `data-subreddit`. Every subreddit list in `Filters/Reddit` breaks if these change.
* The subreddit names. Subreddits get renamed, banned and replaced. A dead name does no harm, but its replacement gets through. The AI, streamer, war and gacha lists age fastest.
* The layout of each search engine, for `Filters/Web/block_indian_sites.txt`. If one changes, that search engine shows Indian sites again, and the rest keep working.
* The `accounts.google.com/gsi/iframe` address in `Filters/Popups/block_sign_in_popups.txt`. If Google moves the popup, it comes back on every site.
* Products that get renamed, like Rufus on Amazon or AI Overviews on Google.
* The addresses in `README.md`. They break if a file, a folder or the branch is renamed, and everyone subscribed stops getting updates.
* The projects under "Lists by other people" in `README.md`. They can be abandoned.

## Every couple of months

1. In uBlock Origin, open the dashboard, go to "Filter lists", and click "Update now". None of these lists should show an error.
2. Open https://www.reddit.com/r/nba with the sports list on. The page should load with no posts.
3. Do the same with https://old.reddit.com/r/nba. It should have no posts either.
4. Scroll r/popular for a few pages with all the lists on. Add a line for any subreddit that got through.
5. Scroll your Reddit home feed. There should be no promoted posts and no "Because you've shown interest in" posts.
6. Sign out, or use a private window, and open https://www.reddit.com with only the suggested and promoted posts lists on. The feed should still be full of posts. Turn on the extras list too, and the sign-up panel on the left and Popular Communities on the right should be gone.
7. Compare the subreddit lists to the current big subreddits in https://github.com/JeffreyCA/subreddits, in `popular.txt`. Add the new ones that fit a topic.
8. Do the same with the `trending` files there and in https://github.com/Dfango/subreddits. They change every day, so click History on a file to see older days. Small subreddits like r/MechanicalPandey only show up in those.
9. Search YouTube for "reaction". There should be no Shorts, and nearly no results.
10. Search YouTube for "nirvana tutorial job". The videos with titles in Odia should be gone, and the guitar lessons should still be there.
11. Search Google for "how do heat pumps work". There should be no AI Overview, and the normal results should all be there.
12. Search Google for "living room ideas". There should be no Pinterest results.
13. Search for "linked list in java" on the search engine you use, with the Indian sites list on. GeeksforGeeks and TutorialsPoint should be gone, and Stack Overflow or W3Schools should still be there.
14. Open https://www.ndtv.com. You should get uBlock Origin's warning page.
15. Search Amazon for "usb c cable". There should be no result marked "Sponsored", and no Rufus button.
16. Open the Steam page of a game you know discloses AI. The title should be red.
17. Open a popular post on X. Replies with a blue check should be gone, and the post itself should still be there.
18. Sign out of Stack Overflow and open https://stackoverflow.com with the sign-in popup list on. No Google popup should appear in the corner.
19. Open the login page there. The Google login button should still show up and work.
20. Open each project and each raw address under "Lists by other people" in `README.md`. The address should show a plain text list, and the project should still be getting updates. Huge AI Blocklist had none between October 2025 and December 2026, so replace it if you find a newer one. If an address is dead, remove it.
21. Change the "Last checked" date at the top.

## If something is wrong

* A list does nothing: the layout changed. Right-click something that should be hidden, choose Inspect, and compare the names around it to the rule.
* You can't work out the new names: look at how others did it. [FrontFilter](https://github.com/fabiomolignoni/FrontFilter) covers Reddit, [Control Panel for YouTube](https://github.com/insin/control-panel-for-youtube) and [Control Panel for Twitter](https://github.com/insin/control-panel-for-twitter) cover YouTube and X, [Google AI Overviews Blocker](https://github.com/zbarnz/Google_AI_Overviews_Blocker) covers Google, and [EasyList](https://github.com/easylist/easylist) covers Amazon.
* A whole feed is empty: one list is hiding every post. Untick the Reddit lists one at a time until the posts come back, starting with suggested and promoted posts.
* One subreddit gets through: check its spelling on Reddit, then add or fix its line.
* A subreddit is hidden that shouldn't be: delete its line. If a word in its name caught it, add it to a `:not(...)` the way passport is in the "sports" rule.
* A post or video is wrongly hidden by a title rule: a keyword is too broad. Remove it, or put `\b` on both sides so it only matches as a whole word.
* One search engine shows blocked sites again: look up the new names in [uBlacklist's layouts](https://github.com/ublacklist/builtin/tree/main/serpinfo), which get updated often, and put them in the first part of every search line in `Filters/Web/block_indian_sites.txt`.
* A raw address gives a 404: a file moved. Put it back where it was, since people are subscribed to the old address.

## When you change something

1. Paste the new rule into "My filters" in uBlock Origin and click "Apply changes". A rule it can't read gets marked as an error.
2. Reload the site and check that it hides what you meant it to, and nothing else.
3. If you added a list, add it to both places in `README.md`.
4. Add an entry to `CHANGELOG.md`.

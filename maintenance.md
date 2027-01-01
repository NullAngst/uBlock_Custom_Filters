# Maintenance

How to check these filter lists every couple of months. There's nothing to build, so it's mostly looking at Reddit with the lists on.

Last checked: not yet

## What can go stale

* The Reddit page layout, which every rule in `Filters/Reddit` depends on. New Reddit puts each post in an `article` with a `shreddit-post` inside, and the name is in `subreddit-prefixed-name`. Old Reddit uses `.thing` with `data-subreddit`. If Reddit renames any of these, the lists stop hiding posts.
* The subreddit names in all three lists. Subreddits get renamed, banned and replaced, and teams move or change names. A dead name does no harm, but its replacement gets through.
* The AI list most of all, since new AI products get new subreddits all the time.
* The raw GitHub addresses in `README.md`. They break if a file, a folder or the branch is renamed, and everyone subscribed stops getting updates.

## Every couple of months

1. Open each raw address from `README.md` in the browser. You should see the plain text of the list.
2. In uBlock Origin, open the dashboard, go to "Filter lists", and click "Update now". All three lists should show no error.
3. With the lists on, open https://www.reddit.com/r/nba. The page should load with no posts.
4. Do the same with https://old.reddit.com/r/nba. It should have no posts either.
5. Repeat both with r/ChatGPT and r/bollywood. Same result.
6. Scroll r/popular for a few pages. There should be no posts from sports, AI or Indian subreddits.
7. Add a line for anything that got through.
8. While scrolling, open uBlock Origin's logger and look at a few hidden posts. They should all belong to the topic.
9. Change the "Last checked" date at the top.

## If something is wrong

* Nothing gets hidden on new or old Reddit: the layout changed. Right-click a post, choose Inspect, find the element around the whole post and the attribute with the subreddit name, then find and replace the old ones in every file in `Filters/Reddit`.
* One subreddit gets through: check its spelling on Reddit, then add or fix its line.
* A subreddit is hidden that shouldn't be: delete its line. If a sports word caught it, add it to a `:not(...)` the way passport and transport are in the "sports" rule.
* A post is wrongly hidden by the Indian list: a keyword is inside another word. Move that keyword into the `\b(?:...)\b` group at the end, in both lines, so it only matches as a whole word.
* A raw address gives a 404: a file moved. Put it back where it was, since people are subscribed to the old address.

## When you change something

1. Paste the new rule into "My filters" in uBlock Origin and click "Apply changes". A rule it can't read gets marked as an error.
2. Reload Reddit and check that it hides what you meant it to.
3. Add an entry to `CHANGELOG.md`.

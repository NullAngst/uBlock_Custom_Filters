# uBlock_Custom_Filters

Filter lists for uBlock Origin that hide posts you don't want to see, for anyone who wants whole topics gone from their feed. Right now they all cover Reddit.

## What you need

* A browser with uBlock Origin installed
* Reddit open in that browser, either the new or the old design, since the lists do nothing in the Reddit app

## The lists

They're in [Filters/Reddit](Filters/Reddit), and you can use any mix of them.

* [Block Indian Sub-Reddits](Filters/Reddit/block_indian_subreddits.txt): hides any post that mentions India, Bollywood or a big Indian city, plus a set of Indian subreddits by name. This one reads post titles, so it reaches into every subreddit.
* [Block AI Sub-Reddits](Filters/Reddit/block_ai_subreddits.txt): hides AI subreddits by name, including the ones that make fun of AI, since those mostly repost it. A post somewhere else that mentions ChatGPT stays.
* [Block Sports Sub-Reddits](Filters/Reddit/block_sports_subreddits.txt): hides major sports, leagues, team subreddits, city sports subreddits, betting, fantasy leagues and trading cards.

## Install

1. Click the uBlock Origin icon, then the gears, to open the dashboard.
2. Open the "Filter lists" tab.
3. Scroll to the bottom and tick "Import".
4. Paste in the address of each list you want, one per line:

   ```text
   https://raw.githubusercontent.com/NullAngst/uBlock_Custom_Filters/main/Filters/Reddit/block_indian_subreddits.txt
   https://raw.githubusercontent.com/NullAngst/uBlock_Custom_Filters/main/Filters/Reddit/block_ai_subreddits.txt
   https://raw.githubusercontent.com/NullAngst/uBlock_Custom_Filters/main/Filters/Reddit/block_sports_subreddits.txt
   ```

5. Click "Apply changes" at the top.
6. Reload Reddit.

Now those posts are hidden as the feed loads, and uBlock Origin picks up changes to the lists by itself.

## Good to know

* A blocked subreddit's own page looks empty too, because its posts are hidden there as well.
* The sports list hides any subreddit with "sports", "football", "soccer", "basketball", "baseball" or "hockey" in its name, or a name that starts with "nfl", "nba", "mlb", "nhl" or "ncaa". That also catches things like r/esports, r/sportscars and r/NBA2k.
* The sports list leaves out things people mostly do themselves, like running, climbing and skiing.
* Hyderabad is also a city in Pakistan, and "West Indian" and "American Indian" contain "Indian", so the Indian list hides those posts too.

## Changing a list

You can't edit a list you subscribed to, so copy it into the "My filters" tab and untick the subscription.

1. To stop hiding a subreddit, delete its line.
2. To hide another one, copy a line and change the name in both places. The first is new Reddit and the second is old Reddit.
3. Click "Apply changes" and reload Reddit.

To keep a list as it is and only let one subreddit back in, add its line to "My filters" with `#@#` in place of `##`. That works for subreddits that have their own line.

## More

* [CHANGELOG.md](CHANGELOG.md): what changed in each update
* [maintenance.md](maintenance.md): what to check every couple of months

## License

CC0 1.0, which puts the lists in the public domain. Use them, change them or add them to your own list, with no credit needed. The full text is in [LICENSE](LICENSE).

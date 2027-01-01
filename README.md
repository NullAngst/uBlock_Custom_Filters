# uBlock_Custom_Filters

Filter lists for uBlock Origin that hide posts, videos and clutter you don't want to see, for anyone who wants whole topics gone from their feed. They cover Reddit, YouTube, Google, Amazon, Steam and X, plus sign-in popups on any site, and you can use any mix of them.

## What you need

* A browser with uBlock Origin installed
* The website open in that browser, since the lists do nothing in the Reddit, YouTube, Amazon, Steam or X apps

## The lists

### Any site

* [block_sign_in_popups](Filters/Popups/block_sign_in_popups.txt): the "Sign in with Google" popup on every site, and the sign-up walls on LinkedIn, X, Pinterest, Quora and Stack Overflow.
* [block_indian_sites](Filters/Web/block_indian_sites.txt): Indian websites, forums and language pages. It hides them from Google, Bing, DuckDuckGo, Brave, Startpage and Ecosia results, and stops them from opening. It covers every address that ends in .in, plus about 300 more sites.

### Reddit

* [block_us_politics_subreddits](Filters/Reddit/block_us_politics_subreddits.txt): US politics, left, right and in between.
* [block_us_news_subreddits](Filters/Reddit/block_us_news_subreddits.txt): US news.
* [block_world_news_subreddits](Filters/Reddit/block_world_news_subreddits.txt): world news, and politics in other countries.
* [block_war_subreddits](Filters/Reddit/block_war_subreddits.txt): current wars, past wars and the military.
* [block_celebrity_subreddits](Filters/Reddit/block_celebrity_subreddits.txt): celebrity gossip, reality TV and the royals.
* [block_streamer_drama_subreddits](Filters/Reddit/block_streamer_drama_subreddits.txt): streamers, YouTubers and podcasters.
* [block_influencer_snark_subreddits](Filters/Reddit/block_influencer_snark_subreddits.txt): influencer snark.
* [block_relationship_story_subreddits](Filters/Reddit/block_relationship_story_subreddits.txt): relationship drama, "am I the asshole" and revenge stories.
* [block_rage_bait_subreddits](Filters/Reddit/block_rage_bait_subreddits.txt): rage bait, public freakouts and cringe.
* [block_gore_fights_crashes_subreddits](Filters/Reddit/block_gore_fights_crashes_subreddits.txt): fights, crashes and gore.
* [block_crypto_stocks_subreddits](Filters/Reddit/block_crypto_stocks_subreddits.txt): crypto, stocks and side hustles.
* [block_gacha_mobile_game_subreddits](Filters/Reddit/block_gacha_mobile_game_subreddits.txt): gacha and mobile games.
* [block_anime_subreddits](Filters/Reddit/block_anime_subreddits.txt): anime, manga and VTubers.
* [block_kpop_subreddits](Filters/Reddit/block_kpop_subreddits.txt): K-pop.
* [block_meme_repost_subreddits](Filters/Reddit/block_meme_repost_subreddits.txt): memes and the big repost subreddits, including r/funny, r/pics and r/videos.
* [block_nsfw_thirst_subreddits](Filters/Reddit/block_nsfw_thirst_subreddits.txt): everything marked NSFW, plus thirst-trap subreddits.
* [block_sports_subreddits](Filters/Reddit/block_sports_subreddits.txt): sports, leagues, teams, city sports, betting, fantasy leagues and trading cards.
* [block_ai_subreddits](Filters/Reddit/block_ai_subreddits.txt): AI, including the subreddits that make fun of it, since those mostly repost it.
* [block_indian_subreddits](Filters/Reddit/block_indian_subreddits.txt): India. This one also reads post titles, so it hides any post that mentions India, Bollywood, a big Indian city or a big Indian language.
* [block_filipino_subreddits](Filters/Reddit/block_filipino_subreddits.txt): the Philippines, including nearly any subreddit with PH at the start or end of its name.
* [block_astrology_subreddits](Filters/Reddit/block_astrology_subreddits.txt): star signs, astrology, tarot, manifesting and personality types like MBTI.
* [block_lgbt_subreddits](Filters/Reddit/block_lgbt_subreddits.txt): LGBT subreddits.
* [block_us_places_subreddits](Filters/Reddit/block_us_places_subreddits.txt): US states and cities. Delete the lines for where you live if you still want those.
* [block_world_places_subreddits](Filters/Reddit/block_world_places_subreddits.txt): countries and cities outside the US.

These hide clutter on any subreddit:

* [block_promoted_posts](Filters/Reddit/block_promoted_posts.txt): ads in feeds and comments.
* [block_suggested_posts](Filters/Reddit/block_suggested_posts.txt): "Because you've shown interest in" posts and suggested communities. The posts part only works on your home feed while you're signed in, since the popular feed is nothing but suggestions.
* [hide_extras](Filters/Reddit/hide_extras.txt): Reddit Answers, games, awards, the sign-up panel, the Popular Communities box and "open in app" nags.

### YouTube

* [block_shorts](Filters/YouTube/block_shorts.txt): Shorts, everywhere except your watch history.
* [block_ai_videos](Filters/YouTube/block_ai_videos.txt): videos that say they are AI in the title.
* [block_sports](Filters/YouTube/block_sports.txt): sports videos.
* [block_reaction_videos](Filters/YouTube/block_reaction_videos.txt): reaction and "first time watching" videos.
* [block_indian_videos](Filters/YouTube/block_indian_videos.txt): Indian videos and channels. It looks for Indian scripts like Hindi and Tamil, Hindi written in English letters, and words like "Bollywood" in the title or channel name.

### Google

* [block_ai_overviews](Filters/Google/block_ai_overviews.txt): AI Overviews, the AI Mode tab and the AI Mode button.
* [block_pinterest_quora](Filters/Google/block_pinterest_quora.txt): Pinterest and Quora results.

### Amazon

* [block_sponsored_results](Filters/Amazon/block_sponsored_results.txt): sponsored results and ad rows.
* [block_ai_assistant](Filters/Amazon/block_ai_assistant.txt): Rufus, the AI shopping assistant.

### Steam

* [flag_ai_games](Filters/Steam/flag_ai_games.txt): turns a game's title red on its store page if it discloses AI content. It can't hide games from search, since Steam doesn't show the disclosure there.

### X

* [block_blue_check_replies](Filters/X/block_blue_check_replies.txt): replies from accounts that pay for a blue check.
* [block_grok](Filters/X/block_grok.txt): Grok buttons and prompts.
* [block_indian_posts](Filters/X/block_indian_posts.txt): posts, replies and trends in Hindi and other Indian languages.

## Install

1. Click the uBlock Origin icon, then the gears, to open the dashboard.
2. Open the "Filter lists" tab.
3. Scroll to the bottom and tick "Import".
4. Paste in the address of each list you want, one per line. They're all under "Addresses" below.
5. Click "Apply changes" at the top.
6. Reload the site.

Now whatever you picked is hidden as the page loads, and uBlock Origin picks up changes to the lists by itself.

## Good to know

* A blocked subreddit's own page looks empty too, because its posts are hidden there as well.
* The Reddit lists hide by subreddit, so a post about politics in r/pics still shows. Only the Indian list reads titles.
* Some Reddit lists match words in the subreddit's name. The sports list hides anything with "sports" or "football" in it, which also catches r/esports and r/sportscars, the meme list hides anything with "meme" or "circlejerk" in it, and the AI list hides anything that starts or ends with AI in capitals.
* With every Reddit topic list on, about half of the popular feed is gone, so Reddit has to load more pages to fill the screen.
* The NSFW list hides everything Reddit marks NSFW, and that includes posts that aren't porn.
* The YouTube lists read titles, so they miss a video that doesn't say what it is, and sometimes hide one that only mentions the word.
* The YouTube, Google, Amazon, Steam and X lists look for English words in a few places, so parts of them won't work in other languages.
* With the Indian sites list on, opening a blocked site shows uBlock Origin's warning page. Click "Proceed" there if you want to go to it anyway.
* The Indian sites list blocks GeeksforGeeks, TutorialsPoint and other coding and tech sites from India. To keep those, use your own copy of the list and delete the three lines under "Tech and coding".
* The sign-in popup list leaves the "Sign in with Google" buttons on login pages alone, so you can still log in with them.
* Chrome and some browsers based on it can show Google's sign-in popup as part of the browser, where no filter can reach it. Turn that off in the site settings under "Third-party sign-in", or whatever your browser calls it.

## Lists by other people

These jobs already have good lists made by others. Nothing from them is copied here, so you subscribe to them directly and get their updates straight from them.

* [AiSList for uBlock Origin](https://github.com/nmknm/ublock-aislist): hides YouTube channels that use AI voices, scripts or pictures, from a list of over 90,000 channels. Use it with `block_ai_videos`, which only catches the videos that admit it.
* [AI uBlock Origin Blacklist](https://github.com/alvi-se/ai-ublock-blacklist): stops you from opening AI content farms, whichever search engine you came from. They still show up in the results.
* [Huge AI Blocklist](https://github.com/laylavish/uBlockOrigin-HUGE-AI-Blocklist): hides sites full of AI pictures from Google, DuckDuckGo and Bing. It was last updated in October 2025, so it misses newer sites.

To add them:

1. Click the uBlock Origin icon, then the gears, to open the dashboard.
2. Open the "Filter lists" tab.
3. Scroll to the bottom and tick "Import".
4. Paste in the address of each one you want, one per line:

   ```text
   https://raw.githubusercontent.com/nmknm/ublock-aislist/main/aislist_ublock.txt
   https://raw.githubusercontent.com/alvi-se/ai-ublock-blacklist/master/list.txt
   https://raw.githubusercontent.com/laylavish/uBlockOrigin-HUGE-AI-Blocklist/main/list.txt
   ```

5. Click "Apply changes" at the top.

Now uBlock Origin checks those lists for updates by itself, the same as the ones here. If one of them hides something it shouldn't, report it to that project.

To hide AI games from Steam search, you need a browser extension that looks each game up, or the "AI Content Disclosed" tag on SteamDB.

## Changing a list

You can't edit a list you subscribed to, so copy it into the "My filters" tab and untick the subscription.

1. To stop hiding a subreddit, delete its line.
2. To hide another one, copy a line and change the name in both places. The first is new Reddit and the second is old Reddit.
3. Click "Apply changes" and reload Reddit.

To keep a list as it is and only let one subreddit back in, add its line to "My filters" with `#@#` in place of `##`. That works for subreddits that have their own line.

## Addresses

### Any site addresses

```text
https://raw.githubusercontent.com/NullAngst/uBlock_Custom_Filters/main/Filters/Popups/block_sign_in_popups.txt
https://raw.githubusercontent.com/NullAngst/uBlock_Custom_Filters/main/Filters/Web/block_indian_sites.txt
```

### Reddit addresses

```text
https://raw.githubusercontent.com/NullAngst/uBlock_Custom_Filters/main/Filters/Reddit/block_us_politics_subreddits.txt
https://raw.githubusercontent.com/NullAngst/uBlock_Custom_Filters/main/Filters/Reddit/block_us_news_subreddits.txt
https://raw.githubusercontent.com/NullAngst/uBlock_Custom_Filters/main/Filters/Reddit/block_world_news_subreddits.txt
https://raw.githubusercontent.com/NullAngst/uBlock_Custom_Filters/main/Filters/Reddit/block_war_subreddits.txt
https://raw.githubusercontent.com/NullAngst/uBlock_Custom_Filters/main/Filters/Reddit/block_celebrity_subreddits.txt
https://raw.githubusercontent.com/NullAngst/uBlock_Custom_Filters/main/Filters/Reddit/block_streamer_drama_subreddits.txt
https://raw.githubusercontent.com/NullAngst/uBlock_Custom_Filters/main/Filters/Reddit/block_influencer_snark_subreddits.txt
https://raw.githubusercontent.com/NullAngst/uBlock_Custom_Filters/main/Filters/Reddit/block_relationship_story_subreddits.txt
https://raw.githubusercontent.com/NullAngst/uBlock_Custom_Filters/main/Filters/Reddit/block_rage_bait_subreddits.txt
https://raw.githubusercontent.com/NullAngst/uBlock_Custom_Filters/main/Filters/Reddit/block_gore_fights_crashes_subreddits.txt
https://raw.githubusercontent.com/NullAngst/uBlock_Custom_Filters/main/Filters/Reddit/block_crypto_stocks_subreddits.txt
https://raw.githubusercontent.com/NullAngst/uBlock_Custom_Filters/main/Filters/Reddit/block_gacha_mobile_game_subreddits.txt
https://raw.githubusercontent.com/NullAngst/uBlock_Custom_Filters/main/Filters/Reddit/block_anime_subreddits.txt
https://raw.githubusercontent.com/NullAngst/uBlock_Custom_Filters/main/Filters/Reddit/block_kpop_subreddits.txt
https://raw.githubusercontent.com/NullAngst/uBlock_Custom_Filters/main/Filters/Reddit/block_meme_repost_subreddits.txt
https://raw.githubusercontent.com/NullAngst/uBlock_Custom_Filters/main/Filters/Reddit/block_nsfw_thirst_subreddits.txt
https://raw.githubusercontent.com/NullAngst/uBlock_Custom_Filters/main/Filters/Reddit/block_sports_subreddits.txt
https://raw.githubusercontent.com/NullAngst/uBlock_Custom_Filters/main/Filters/Reddit/block_ai_subreddits.txt
https://raw.githubusercontent.com/NullAngst/uBlock_Custom_Filters/main/Filters/Reddit/block_indian_subreddits.txt
https://raw.githubusercontent.com/NullAngst/uBlock_Custom_Filters/main/Filters/Reddit/block_filipino_subreddits.txt
https://raw.githubusercontent.com/NullAngst/uBlock_Custom_Filters/main/Filters/Reddit/block_astrology_subreddits.txt
https://raw.githubusercontent.com/NullAngst/uBlock_Custom_Filters/main/Filters/Reddit/block_lgbt_subreddits.txt
https://raw.githubusercontent.com/NullAngst/uBlock_Custom_Filters/main/Filters/Reddit/block_us_places_subreddits.txt
https://raw.githubusercontent.com/NullAngst/uBlock_Custom_Filters/main/Filters/Reddit/block_world_places_subreddits.txt
https://raw.githubusercontent.com/NullAngst/uBlock_Custom_Filters/main/Filters/Reddit/block_promoted_posts.txt
https://raw.githubusercontent.com/NullAngst/uBlock_Custom_Filters/main/Filters/Reddit/block_suggested_posts.txt
https://raw.githubusercontent.com/NullAngst/uBlock_Custom_Filters/main/Filters/Reddit/hide_extras.txt
```

### YouTube addresses

```text
https://raw.githubusercontent.com/NullAngst/uBlock_Custom_Filters/main/Filters/YouTube/block_shorts.txt
https://raw.githubusercontent.com/NullAngst/uBlock_Custom_Filters/main/Filters/YouTube/block_ai_videos.txt
https://raw.githubusercontent.com/NullAngst/uBlock_Custom_Filters/main/Filters/YouTube/block_sports.txt
https://raw.githubusercontent.com/NullAngst/uBlock_Custom_Filters/main/Filters/YouTube/block_reaction_videos.txt
https://raw.githubusercontent.com/NullAngst/uBlock_Custom_Filters/main/Filters/YouTube/block_indian_videos.txt
```

### Google addresses

```text
https://raw.githubusercontent.com/NullAngst/uBlock_Custom_Filters/main/Filters/Google/block_ai_overviews.txt
https://raw.githubusercontent.com/NullAngst/uBlock_Custom_Filters/main/Filters/Google/block_pinterest_quora.txt
```

### Amazon addresses

```text
https://raw.githubusercontent.com/NullAngst/uBlock_Custom_Filters/main/Filters/Amazon/block_sponsored_results.txt
https://raw.githubusercontent.com/NullAngst/uBlock_Custom_Filters/main/Filters/Amazon/block_ai_assistant.txt
```

### Steam addresses

```text
https://raw.githubusercontent.com/NullAngst/uBlock_Custom_Filters/main/Filters/Steam/flag_ai_games.txt
```

### X addresses

```text
https://raw.githubusercontent.com/NullAngst/uBlock_Custom_Filters/main/Filters/X/block_blue_check_replies.txt
https://raw.githubusercontent.com/NullAngst/uBlock_Custom_Filters/main/Filters/X/block_grok.txt
https://raw.githubusercontent.com/NullAngst/uBlock_Custom_Filters/main/Filters/X/block_indian_posts.txt
```

## More

* [CHANGELOG.md](CHANGELOG.md): what changed in each update
* [maintenance.md](maintenance.md): what to check every couple of months

## License

CC0 1.0, which puts the lists in the public domain. Use them, change them or add them to your own list, with no credit needed. The full text is in [LICENSE](LICENSE).

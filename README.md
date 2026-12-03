# Instaloader and instagram-private-api alternative: Instagram data with the SocialTap API

Working code for the SocialTap guides for Instaloader and instagram-private-api users. Each program calls the published SocialTap SDK, catches the errors the endpoint can return by their classes and, on a list, walks its pages with a page and a credit guard.

Get an API key at [socialtap.dev/signup/](https://socialtap.dev/signup/?ref=gh-instaloader-alternative). Every account starts with 100 free credits.

## Python: replacing Instaloader

Instaloader works until Instagram answers "Please wait a few minutes before you try again". Here is the same Instagram data from one request, with no account to sign in and nothing to get banned.

The guide: [Instaloader Alternative: Instagram Data in Python With No Login](https://socialtap.dev/guides/instaloader-alternative/?ref=gh-instaloader-alternative)

```sh
cd python
pip install -r requirements.txt
export SOCIALTAP_API_KEY=<your key>
python instagram_posts.py
```

## Node.js: replacing instagram-private-api

instagram-private-api signs in as an Instagram account and pretends to be the mobile app, and its free version hasn't changed since 2024. Here is the same data in Node.js, logged out, from one request.

The guide: [instagram-private-api Alternative: Instagram Data in Node.js](https://socialtap.dev/guides/instagram-private-api-alternative/?ref=gh-instaloader-alternative)

```sh
cd node
npm install
export SOCIALTAP_API_KEY=<your key>
node instagram_posts.mjs
```

The code here is generated from the SocialTap SDK's own examples, so it matches the published package.

## More from SocialTap

- For other libraries: [praw-alternative](https://github.com/SocialTapDev/praw-alternative) (PRAW and snoowrap), [snscrape-alternative](https://github.com/SocialTapDev/snscrape-alternative) (snscrape and twitter-scraper), [tiktokapi-alternative](https://github.com/SocialTapDev/tiktokapi-alternative) (TikTokApi and tiktok-scraper) and [youtube-transcript-api-alternative](https://github.com/SocialTapDev/youtube-transcript-api-alternative) (youtube-transcript-api and youtube-transcript).
- The SDKs: [TypeScript](https://github.com/SocialTapDev/socialtap-node), [Python](https://github.com/SocialTapDev/socialtap-python) and [Go](https://github.com/SocialTapDev/socialtap-go).
- [Docs](https://socialtap.dev/docs/?ref=gh-instaloader-alternative), [pricing](https://socialtap.dev/pricing/?ref=gh-instaloader-alternative) and [the changelog](https://socialtap.dev/docs/changelog/?ref=gh-instaloader-alternative).

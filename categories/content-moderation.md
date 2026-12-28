# Content Moderation

Use this category for policy and abuse decisions over user-generated content at volume.

## Submission format

```md
- [Name](URL) - Industry: one-sentence description of the Jev use case.
```

## Entries

- [S1 Discord Moderator](https://github.com/brainstormity/S1-Discord-Moderator) - Community moderation: Discord bot that classifies incoming messages for spam and scams and escalates through warning and timeout steps, using Gemini Decision 2 by default and keeping Jev when only `TYPESAFE_API_KEY` is set, and feeding pardoned AI spam and scam flags back as safe precedent.
- [jev-spam-eval](https://github.com/bitnovus/jev-spam-eval) - Spam filtering: zero-shot spam classification with Jev `Boolean` questions, benchmarked against TF-IDF baselines.
- [mastra-jev-moderation](https://github.com/CodeAlive-AI/mastra-jev-moderation) - AI assistants: Mastra input processor that asks Jev a `Boolean` "must this message be blocked?" plus a category `Choice` in one request, aborting the turn at 0.7 and failing open behind a deadline and circuit breaker; in production it blocked 9/9 hostile and 0/49 real messages at ~0.4 s median, about 4× cheaper than an LLM moderator.
- [Jev Chat for Twitch](https://github.com/ethanplusai/jev-chat-for-twitch) `{type: extension}` - Live chat filtering: bring-your-own-key Chrome extension that reads a Twitch channel's chat over the anonymous IRC WebSocket, asks Jev one category `Choice` per message in batches of 20, and shows a second column of only the messages matching a chosen intent (helpful, questions, funny, feedback); about 504 input tokens per message, roughly $0.15 per hour on a 2-message-per-second chat and $0.76 per hour at 50 per second.
- [profanity-checker](https://github.com/4rays/profanity-checker) - Trust & safety: Cloudflare Worker that asks Jev `Noul` for literal profanity in text or usernames and a second `Noul` for phonetic or look-alike disguise (`a55h0le`, `mike_hunt`); the threshold, `max()` policy, JSON response, and OpenAPI schema live in Worker code and the endpoint is callable from other Workers via service bindings.
- [jev_antispam_bot](https://github.com/backmeupplz/jev_antispam_bot) - Telegram moderation: minimal grammY anti-spam bot that asks Jev about each message, with ten test files behind it.
- [jev-slop-guard](https://github.com/davertor/jev-slop-guard) `{type: extension}` - Social feed filtering: bring-your-own-key Chrome extension that asks Jev one `Choice` (`slop` / `not_slop`) per X and LinkedIn post as it scrolls into view, blurring and stamping anything at or above a user-set threshold (default 0.7) behind a "Show the post" override, with a three-request concurrency cap and one cached verdict per post so scrolling never blocks.
- [slop-block](https://github.com/alexzomai/slop-block) `{type: extension}` - Video feeds: Chrome extension that asks Jev one `Noul` per user-written tag about each YouTube card, using the title, channel and a short description, through TypeSafe or OpenRouter, and hides or keeps the card when the probability clears a threshold that defaults to 0.7, at about $0.016 per 1,000 videos.
- [BanHammerBot](https://github.com/crzidea/BanHammerBot) `{type: self-hosted}` - Telegram moderation: asks Jev 1.14 three `Noul` questions (unsolicited advertising, disruptive spam, profile promotion) about the message, avatar and recent context, allows below 0.70, records a review from 0.70, and bans and deletes only at 0.98 when dry-run is off, taking the max of the ad and spam probabilities.
- [chaperone-chat](https://github.com/HypnoLabs-io/chaperone-chat) `{type: library}` - Anonymous chat: after deterministic contact rules, asks Jev 1.13 one `Noul` on the new message, sends it below the review cutoff (0.20 on off-platform, 0.25 on details-only), holds an appeal until the 0.50 block cutoff and refuses at or above it; on jev-1.13.0, none of the clean messages that reached Jev in the 595-item corpus were refused outright.

# Hi, I'm the builder behind Ride Nearby

I'm a passionate mountain biker building a project for the community. My mission is to help more people and kids find and ride pump tracks around the world.

[Ride Nearby](https://ridenearby.com)

## Ride Nearby: find your next place to ride

**[Ride Nearby](https://ridenearby.com)** is a free directory of **1,616 pump tracks, bike parks and trail networks across Canada and the United States**, with each listing tied back to its official source.

- **Coverage:** 12 Canadian provinces and territories, and all 50 US states plus DC.
- **Each listing** covers access, admission and facilities.
- **Filters:** venue type, surface, beginner areas, free riding, lift access, parking, toilets and rentals.
- **Community input:** a public "suggest a venue" form takes community submissions, which are then triaged.
- **Stack:** Next.js, Supabase (database and edge functions) and Vercel.

### The hard part is the data

Venue information is spread across municipal pages, club sites and social posts, and much of it goes stale. Research runs in a separate pipeline, and venues reach the live site through small, reviewed releases, so a correction from a venue owner can be published without touching the rest of the catalogue.

## How Grok Bot powers Ride Nearby

Grok Bot is part of Ride Nearby's infrastructure. A team of Grok Bot agents works on the project:

- **Ride Nearby bot:** does venue research and keeps the venue data current.
- **Software Developer bot:** builds features and fixes, with tests.
- **Code Reviewer bot:** independently reviews every change for correctness and security before anything ships.
- **Chief-of-staff bot:** coordinates the team.
- **The builder:** approves what ships.

### Built with Grok Bot: a security hardening rollout

The agent team built and shipped a security hardening rollout for the live site:

- stricter browser security headers, including HSTS
- locked-down database access policies
- a purge of expired community suggestions
- hardened server functions behind the public "suggest a venue" form

### What's next for Grok Bot

An agent whose only job is to work through venues that are still missing data, find the official source, and propose an update for review before anything is published. Each venue can take many searches and several sources to settle, which is where I hit Grok Bot usage limits today.

## Roadmap

With a lot more token usage, I could:

- add **camping** information
- add **bike shops**
- add **emergency services** information
- expand the network to **Asia and South America**

## Links

- Ride Nearby: https://ridenearby.com
- GitHub: https://github.com/ChupaAI

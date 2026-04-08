---
title: "BYOB Sports"
excerpt: "Cross-platform tennis app for matchmaking, community, and coaching — serving 2000+ users on iOS and Android."
tech: "React Native · Supabase · PostgreSQL · Google Cloud · TypeScript"
github: ""
appstore: "https://apps.apple.com/us/app/byob-sports-social-tennis-app/id6751515573"
playstore: "https://play.google.com/store/apps/details?id=com.byobsports&hl=en_US&pli=1"
collection: portfolio
---

A cross-platform tennis app serving 2000+ users. I owned the full stack — schema design, backend pipelines, API layer, and iOS/Android releases.

- Social feed with geo-targeted push notifications via Postgres triggers → Supabase Edge Functions → Google Cloud
- Player discovery with a 5-dimension filter system using denormalized counters and PostGIS spatial indexes
- Replaced Elasticsearch with Postgres trigram indexes — eliminated $200+/month infra cost and a full sync pipeline
- Four-layer image cache (in-memory → AsyncStorage → Upstash Redis → Supabase Storage) for instant photo loads
- Real-time messaging across match chats, DMs, and event chats with optimistic sends and local persistence
- 94% test coverage across 47 Jest suites

---
layout: archive
title: "CV"
permalink: /cv/
author_profile: true
redirect_from:
  - /resume
---

{% include base_path %}

You can also download a PDF version: [Akshay Kamath — Resume](/files/Akshay Kamath-Resume.pdf)

Education
======
* M.S. in Computer Science and Engineering, UC San Diego, Expected June 2027
* B.S. in Computer Science, UC Santa Cruz, GPA: 3.94, June 2025

Work Experience
======
* **Software Engineering Intern** — Amazon Web Services, Santa Clara, CA *(Summer 2026)*

* **Software Engineer (Contract)** — BYOB Sports, Miami, FL (remote) *(May 2025 – Present)*
  * Owned the full-stack React Native app (2000+ users) from database schema to iOS/Android release, shipping features across core player discovery, social feed, messaging, and in-app payments
  * Built a social feed that fires geo-targeted push notifications to players within 25 miles via a Postgres trigger → Supabase Edge Function → Google Cloud pipeline, eliminating manual notification code and coupling
  * Designed a player discovery feed with a 5-dimension filter system (skill, gender, age, distance, activity) that surfaces active players through denormalized counters and PostGIS spatial indexes
  * Ripped out Elasticsearch entirely and replaced it with Postgres trigram indexes for name/location search, eliminating $200+/month infra cost, removing a sync layer, and reducing latency from 3+ hops to 1 in-process query
  * Implemented a four-layer image cache (in-memory → AsyncStorage → Upstash Redis → Supabase Storage API) that makes private image loads feel instant without polling the storage API on every scroll
  * Built real-time messaging (match chats, DMs, event chats) with optimistic sends, edit/delete, and local persistence across app restarts using Supabase subscriptions and MMKV caching
  * Achieved 94% test coverage with 47 Jest suites across components, hooks, and utilities to catch regressions

* **Founder and Lead Backend Engineer** — Revive *(January 2025 – May 2025)*
  * Developed a nutrition app delivering personalized, research-backed health insights for tracked meals
  * Built a secure Spring Boot backend with 25+ REST APIs using JWT authentication and PostgreSQL
  * Enhanced scalability with Redis caching and Bucket4j rate limiting

* **Software Engineering Intern** — Seam, San Francisco, CA *(June 2024 – December 2024)*
  * Engineered a B2B platform with Next.js, Flask, and PostgreSQL connecting 100+ sellers with enterprise clients
  * Designed and deployed a LangChain RAG AI assistant trained on proprietary data

Projects
======
* **RentMatch** — Next.js, Java, Spring Boot, Spring Security, Hibernate, MySQL, JWT, WebSockets, Docker
  * Platform to connect aspiring renters based on housing preferences
  * Built 10+ REST APIs in Spring Boot with Hibernate ORM and optimized SQL queries
  * Secured user sessions with Spring Security, Bcrypt, and JWTs for role-based authentication
  * Integrated real-time messaging using STOMP over WebSockets

Skills
======
* **Languages:** Java, JavaScript/TypeScript, Python, SQL
* **Frameworks:** Spring Boot, React Native, React.js, Next.js, Node.js, Express.js, Flask, FastAPI
* **DevOps & Cloud:** Docker, AWS, Google Cloud, Supabase, Firebase
* **Databases:** PostgreSQL, MySQL, Redis

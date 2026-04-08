---
permalink: /
title: "Akshay Kamath"
author_profile: true
redirect_from: 
  - /about/
  - /about.html
---

<style>
.home-intro {
  margin-bottom: 2rem;
}

.home-intro p {
  font-size: 1rem;
  color: #444;
  line-height: 1.7;
  margin-bottom: 1.2rem;
}

.home-btns {
  display: flex;
  flex-wrap: wrap;
  gap: 0.5rem;
  margin-top: 1rem;
}

.home-btn {
  display: inline-block;
  padding: 0.45rem 1.1rem;
  border-radius: 7px;
  font-size: 0.82rem;
  font-weight: 600;
  text-decoration: none !important;
  transition: background 0.15s ease, transform 0.15s ease;
}

.home-btn:hover { transform: translateY(-1px); }

.home-btn-primary {
  background: #1a1a1a;
  color: #fff !important;
  border: 1px solid #1a1a1a;
}
.home-btn-primary:hover { background: #333; }

.home-btn-outline {
  background: #fff;
  color: #333 !important;
  border: 1px solid #ddd;
}
.home-btn-outline:hover { background: #f5f5f5; }

/* Skills */
.skills-section {
  margin: 2.2rem 0;
}

.section-label {
  font-size: 0.7rem;
  font-weight: 700;
  text-transform: uppercase;
  letter-spacing: 0.1em;
  color: #999;
  margin-bottom: 1rem;
}

.skill-group {
  margin-bottom: 1.1rem;
}

.skill-group-label {
  font-size: 0.68rem;
  text-transform: uppercase;
  letter-spacing: 0.07em;
  color: #bbb;
  margin-bottom: 0.45rem;
  font-weight: 600;
}

.skill-icons {
  display: flex;
  flex-wrap: wrap;
  gap: 0.4rem;
}

.skill-icon {
  position: relative;
  display: inline-flex;
  align-items: center;
  justify-content: center;
  width: 2.2rem;
  height: 2.2rem;
  border-radius: 7px;
  background: #f4f4f4;
  border: 1px solid #e8e8e8;
  cursor: default;
  transition: background 0.15s ease, transform 0.15s ease;
}

.skill-icon:hover {
  background: #eaeaea;
  transform: translateY(-2px);
}

.skill-icon i { font-size: 1.25rem; }

.skill-icon::after {
  content: attr(data-name);
  position: absolute;
  bottom: calc(100% + 7px);
  left: 50%;
  transform: translateX(-50%);
  background: #1a1a1a;
  color: #fff;
  padding: 3px 8px;
  border-radius: 5px;
  font-size: 0.68rem;
  white-space: nowrap;
  opacity: 0;
  pointer-events: none;
  transition: opacity 0.15s ease;
  z-index: 10;
}

.skill-icon::before {
  content: '';
  position: absolute;
  bottom: calc(100% + 3px);
  left: 50%;
  transform: translateX(-50%);
  border: 4px solid transparent;
  border-top-color: #1a1a1a;
  opacity: 0;
  pointer-events: none;
  transition: opacity 0.15s ease;
}

.skill-icon:hover::after,
.skill-icon:hover::before { opacity: 1; }

/* Featured */
.featured-section { margin: 2.2rem 0; }

.featured-cards {
  display: grid;
  gap: 0.9rem;
  margin-top: 0.8rem;
}

.featured-card {
  border: 1px solid #e8e8e8;
  border-radius: 9px;
  padding: 1rem 1.2rem;
  background: #fff;
  box-shadow: 0 1px 5px rgba(0,0,0,0.05);
  transition: box-shadow 0.2s ease, transform 0.2s ease;
}

.featured-card:hover {
  box-shadow: 0 4px 14px rgba(0,0,0,0.09);
  transform: translateY(-2px);
}

.featured-card-header {
  display: flex;
  justify-content: space-between;
  align-items: baseline;
  flex-wrap: wrap;
  gap: 0.3rem;
  margin-bottom: 0.25rem;
}

.featured-card-title {
  font-weight: 700;
  font-size: 0.95rem;
  color: #111;
}

.featured-card-date {
  font-size: 0.72rem;
  color: #aaa;
}

.featured-card-role {
  font-size: 0.78rem;
  color: #666;
  margin-bottom: 0.5rem;
}

.featured-card-desc {
  font-size: 0.83rem;
  color: #555;
  line-height: 1.55;
}

.featured-see-all {
  display: inline-block;
  margin-top: 0.8rem;
  font-size: 0.8rem;
  font-weight: 600;
  color: #555 !important;
  text-decoration: none !important;
}

.featured-see-all:hover { color: #111 !important; }
</style>

<div class="home-intro">
  <p>I am a Software Engineer and UC San Diego MSCS student focused on building scalable, performant production systems. I am also an incoming Software Engineering Intern at AWS, with the SageMaker Unified Studio team.</p>
  <p>As the lead engineer for BYOB Sports, I architected and launched a cross-platform React Native app serving thousands of active users. Owning the platform end-to-end, from the mobile client to backend services, databases, and cloud infrastructure, gave me hands-on experience optimizing performance and scaling reliable, real-world systems.</p>

  <div class="home-btns">
    <a href="{{ '/projects/' | relative_url }}" class="home-btn home-btn-primary">View Projects</a>
    <a href="/cv/" class="home-btn home-btn-outline">CV</a>
    <a href="https://github.com/AkshayKamath12" target="_blank" class="home-btn home-btn-outline">GitHub</a>
    <a href="https://linkedin.com/in/akshaykam" target="_blank" class="home-btn home-btn-outline">LinkedIn</a>
  </div>
</div>

<div class="skills-section">
  <div class="section-label">Tech Stack</div>

  <div class="skill-group">
    <div class="skill-group-label">Languages</div>
    <div class="skill-icons">
      <span class="skill-icon" data-name="Java"><i class="devicon-java-plain colored"></i></span>
      <span class="skill-icon" data-name="TypeScript"><i class="devicon-typescript-plain colored"></i></span>
      <span class="skill-icon" data-name="JavaScript"><i class="devicon-javascript-plain colored"></i></span>
      <span class="skill-icon" data-name="Python"><i class="devicon-python-plain colored"></i></span>
      <span class="skill-icon" data-name="SQL"><i class="devicon-postgresql-plain colored"></i></span>
    </div>
  </div>

  <div class="skill-group">
    <div class="skill-group-label">Backend & Frameworks</div>
    <div class="skill-icons">
      <span class="skill-icon" data-name="Spring Boot"><i class="devicon-spring-plain colored"></i></span>
      <span class="skill-icon" data-name="Node.js"><i class="devicon-nodejs-plain colored"></i></span>
      <span class="skill-icon" data-name="Express"><i class="devicon-express-original"></i></span>
      <span class="skill-icon" data-name="Flask"><i class="devicon-flask-original colored"></i></span>
      <span class="skill-icon" data-name="FastAPI"><i class="devicon-fastapi-plain colored"></i></span>
    </div>
  </div>

  <div class="skill-group">
    <div class="skill-group-label">Frontend & Mobile</div>
    <div class="skill-icons">
      <span class="skill-icon" data-name="React / React Native"><i class="devicon-react-original colored"></i></span>
      <span class="skill-icon" data-name="Next.js"><i class="devicon-nextjs-plain colored"></i></span>
    </div>
  </div>

  <div class="skill-group">
    <div class="skill-group-label">Databases</div>
    <div class="skill-icons">
      <span class="skill-icon" data-name="PostgreSQL"><i class="devicon-postgresql-plain colored"></i></span>
      <span class="skill-icon" data-name="MySQL"><i class="devicon-mysql-plain colored"></i></span>
      <span class="skill-icon" data-name="Redis"><i class="devicon-redis-plain colored"></i></span>
    </div>
  </div>

  <div class="skill-group">
    <div class="skill-group-label">Cloud & DevOps</div>
    <div class="skill-icons">
      <span class="skill-icon" data-name="AWS"><i class="devicon-amazonwebservices-plain-wordmark colored"></i></span>
      <span class="skill-icon" data-name="Google Cloud"><i class="devicon-googlecloud-plain colored"></i></span>
      <span class="skill-icon" data-name="Docker"><i class="devicon-docker-plain colored"></i></span>
      <span class="skill-icon" data-name="Supabase"><i class="devicon-supabase-plain colored"></i></span>
      <span class="skill-icon" data-name="Firebase"><i class="devicon-firebase-plain colored"></i></span>
    </div>
  </div>
</div>

<div class="featured-section">
  <div class="section-label">Experience</div>
  <div class="featured-cards">

    <div class="featured-card">
      <div class="featured-card-header">
        <span class="featured-card-title">Amazon Web Services</span>
        <span class="featured-card-date">Summer 2026</span>
      </div>
      <div class="featured-card-role">Incoming SDE Intern · SageMaker Unified Data Studio · Santa Clara, CA</div>
    </div>

    <div class="featured-card">
      <div class="featured-card-header">
        <span class="featured-card-title">BYOB Sports</span>
        <span class="featured-card-date">May 2025 – Present</span>
      </div>
      <div class="featured-card-role">Software Engineer (Contract) · Remote</div>
      <div class="featured-card-desc">Owned the full React Native stack for a tennis app serving 2000+ users — from database schema and Postgres triggers to iOS/Android releases. Replaced Elasticsearch with Postgres trigram indexes, built a geo-targeted notification pipeline, and shipped real-time messaging with optimistic updates.</div>
    </div>

    <div class="featured-card">
      <div class="featured-card-header">
        <span class="featured-card-title">Seam</span>
        <span class="featured-card-date">Jun – Dec 2024</span>
      </div>
      <div class="featured-card-role">Software Engineering Intern · San Francisco, CA</div>
      <div class="featured-card-desc">Built a B2B platform connecting 100+ sellers with enterprise clients using Next.js, Flask, and PostgreSQL. Designed and deployed a LangChain RAG assistant trained on proprietary data.</div>
    </div>

  </div>
  <a href="/cv/" class="featured-see-all">View full CV →</a>
</div>
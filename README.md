# Yiqiao (Emily) Huang — Portfolio

Deployed via:
https://yiqiaohuang.com/ , 
https://emilyhuang.dev/

Prefer paper? Grab the [PDF version](Yiqiao_Emily_Huang_Portfolio.pdf): 8 pages, every link still clickable.

Welcome to the one corner of the internet where I control the color palette.

I'm a Computer Science student at the University of Florida, minoring in Business (class of 2028). I train computer vision models for research, build full-stack and AI products, and advise companies on AI and cloud infrastructure. Sleep is on the roadmap. It keeps getting pushed to the next sprint.

### How I got here

I didn't start in Computer Science. I started in Computer Engineering, where I learned two things: how to wire a breadboard, and how it feels to wire seven labs' worth of them while surviving on zero breaks. I spent 20+ hours on each lab, untangling jumper wires and rechecking every connection, and they still didn't work. Twenty hours. Per lab. Still nothing. I got deflated.

Here's why it stung. In high school I was the all-A's honors student. I didn't drop things. My academic ego had never been told no, and suddenly it was being told no by a breadboard. Leaving Computer Engineering felt like failing out loud, and my ego took it personally for a while.

It was for the better. I pivoted to CS, and I didn't dip a toe in. I went **ALL IN**. I mean *ALL IN*: CS, AI systems, and building things nonstop. Not "someday" projects. Real products, with real users, shipped. In software, a mistake costs a `Ctrl+Z` instead of a fried component. Turns out the problem was never building things. I just wanted to build things that could ship.

And I did. Not to brag, but I built Momentum-er. Meyay.ai is a team effort with my dad, and honestly, we make such a good team. 

Plot twist: I went back to hardware anyway. Not for a grade this time, just because I refused to let the breadboard win. Even as a CS major, I taught myself Arduino from scratch with YouTube, tutorials and a lot of manuals, one blinking LED at a time. This time it worked. The breadboard and I are on speaking terms again.

This repo is my portfolio site: one page, a lot of beetles, and a city skyline that has opinions about sunsets.

---

## What's inside

### Products I've shipped

**[Momentum-er](https://momentum-er.com/)**: a gamified AI task manager

*The origin story:* Momentum-er started life as a class project, the kind that's supposed to get graded and then quietly retire to a forgotten folder. It didn't retire. I kept adding features long after the grade came back: an AI coach, then a campus, then a sushi bar, then actual users. At some point a homework assignment turned into a product with a domain name and an incubator spot. Nobody warned me that "just one more feature" never ends.

*Why the name?* Momentum is mass times velocity: **p = mv**. After the whole Computer Engineering setback, that felt like the most fitting name I could pick. You don't need to be fast, and you don't need to be perfect. You just need to keep moving, and the momentum builds. Am I right? Keep moving forward!

Ember, the AI coach, turns real progress into XP, streaks and a cartoon UF campus you can actually walk around. Study in Smathers Library on a focus timer, spend XP at the Broward sushi bar, play alligator mini-games, and check in at Turlington for points. Every building does something, which is more than most class projects can say a semester later.

- 50+ users in 4 countries, none of them my mom. Probably.
- 60+ API endpoints and 18 tables, built end to end: Flask API, database, frontend, sign-in and the AI coaching.
- AI coaching that fails over across models, because Ember does not take sick days.
- Selected for UF's Gator Hatchery incubator.

**[Meyay.ai](https://meyay.ai/)**: describe an app, get a real one

Six AI agents plan, build, review, security-check and test each app before anyone sees it. I build the Studio, the website and the backend on Cloudflare Workers, D1 and R2.

- One prompt made Neon Brick Breaker: mouse and touch controls, scoring, three lives, and Start, Pause and Restart buttons. Yes, I've played it. No, I won't share my high score.
- Prompt to working app in minutes. Writing the prompt is the hard part, so the Studio shows people how to write better ones.

**[Bark and Ambrosia Beetle Gallery](https://barkandambrosiagallery.org/)**: the world's largest collection of bark and ambrosia beetle images

A research platform where computer vision does the squinting so scientists don't have to.

- **IBBI-AI**: upload a photo and it finds and names the beetles in it, across 400 species, with confidence at every level from subfamily to species. I contributed to it and linked it to the taxonomy browser and annotation tool.
- **A 318-test CI suite**, because beetles deserve reliable software too.
- **A Redis cache** that cut database queries per page from 47 to 9. Pages are 17x faster in benchmarks.
- **Labeling as a game**: players compare specimens and flag bad photos. Answers are checked against validated IDs, and the reviewed ones become training data. Citizen science, now with a high score.

### Other projects

| Project | What it does | Stack |
| --- | --- | --- |
| [Bug Finder](https://github.com/APCSAemily/Bug_Finder) | Detects and counts insects in photos, using a YOLO11 model I fine-tuned on 15,000 lab images. 0.96 mAP50 on beetles, which is better than my eyesight. | FastAPI, YOLO11, HiPerGator GPUs |
| [AI-Powered PCB Analyzer](https://github.com/Deepika-muchukota/Aeronix_Hackathon_PCB_Analyzer) | Aeronix Hackathon, team of 4. Reads circuit board design files and writes hardware test plans with RAG. I built the full stack and pitched it to the judges. | Python, Streamlit, OpenAI, Chroma |
| [Checkmate escalated alerts](https://github.com/ramfam101/Checkmate/pull/73) | Re-alerts chosen channels when a service stays down, for the people who silenced the first alert. 21 files, frontend to backend. | React, TypeScript, Node.js, MongoDB |

### Content

Software builds, app demos, and Calculus 3 for anyone brave enough. 41.7K views and 338 subscribers so far.

- YouTube: [@emilylemonly1](https://www.youtube.com/@emilylemonly1)
- TikTok: [@emily.lemon1y](https://www.tiktok.com/@emily.lemon1y)

### Experience

| When | Role | Where |
| --- | --- | --- |
| Nov 2026 – now | Enterprise Tech Consultant, AI & Cloud | Guidepoint |
| Sep 2026 – now | Computer Vision Intern | UF Forest Entomology Lab |
| May 2026 – now | Full-Stack Engineer | Momentum-er |
| May 2026 – now | Full-Stack Engineer Intern | AZ3 Synthelligence (Meyay.ai) |
| Feb 2026 – Dec 2026 | Open Source Contributor | Mem0 (YC S24) |
| Dec 2024 – Jun 2026 | AI Trainer | Outlier |

Yes, several of those say "now". See the note above about sleep.

### Skills

- **Languages:** Python, TypeScript, JavaScript, Java, C++, SQL, HTML/CSS
- **Web and data:** React, Django, Flask, FastAPI, Node.js, PostgreSQL, SQLite, Redis, MongoDB
- **AI and ML:** YOLO object detection, LLM integration, agentic AI, RAG, vector embeddings, MCP
- **Cloud and DevOps:** Docker, GitHub Actions CI, Cloudflare Workers, AWS, GCP, Azure, SLURM. AWS Certified Cloud Practitioner.

---

## Running it

It's one static page. No framework, no build step, no `node_modules` the size of a small moon.

1. Open `index.html` in a browser.
2. That's it. That's the whole step.

You can also put the folder on any static host, such as GitHub Pages.

### What's in the folder

- `index.html`: the whole site. HTML, CSS and a little JavaScript, all in one file.
- `*.webp`: screenshots, posters and YouTube thumbnails.
- `*.mp4`: short demo clips. They play only while they're on screen, so your laptop fan can relax.
- `Yiqiao_Emily_Huang_Portfolio.pdf`: the whole site as an 8-page PDF, for job portals and anyone who likes to print things.

### Little details you might miss

- **The skyline changes with the time of day, sort of.** The page opens at sunset, fades to daylight as you scroll, and turns back to dusk at the bottom, where the windows light up gold.
- **Dark mode** turns the sunset into a deep purple night.
- **Reduced motion** is respected: if your system asks for less motion, the videos stop autoplaying and show their controls.

---

## Let's Ship.

I'm open to software engineering and AI/ML internships for Summer 2027. Find me on [LinkedIn](https://www.linkedin.com/in/emily-h-profile), [GitHub](https://github.com/APCSAemily), [YouTube](https://www.youtube.com/@emilylemonly1) or [TikTok](https://www.tiktok.com/@emily.lemon1y).

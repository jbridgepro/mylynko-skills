# Third-party Claude skills

These folders are copied unchanged from MIT-licensed upstream repositories. Each folder keeps its upstream LICENSE.

| Skills | Source | Commit |
| --- | --- | --- |
| gsap-core, gsap-timeline, gsap-scrolltrigger, gsap-plugins, gsap-utils, gsap-react, gsap-frameworks, gsap-performance | https://github.com/greensock/gsap-skills (official, by GreenSock) | aed9cfd3277740755f6bfc1155c7aa645403b760 |
| threejs-* (13 skills, three.js r186) | https://github.com/CloudAI-X/threejs-skills | 0e181866f095b5f06d005133876e926515390d95 |
| taste-copywriting | https://github.com/Leonxlnx/taste-skill (Taste Skill 2.6) | bada7b70eb0c0f0d59ebfeac5c3022d54646b0eb |

All of these are instruction files only: no scripts, hooks or install steps.

The main Taste design skill (design-taste-frontend) is not included yet. Its full kit is about 120 MB with 200+ Node scripts, a Stop hook that runs one of them after each Claude turn, a headless Chrome check, and downloads of photos, icons and fonts from a fixed list of sites. It was left out pending review.

To update, re-copy the SKILL.md files from the sources above.

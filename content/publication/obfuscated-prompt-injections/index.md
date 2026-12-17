---
title: "Obfuscation as the Next Stage of Prompt Injections"
authors:
- Andrei Baroian
- Jie Zhang
- admin
- Florian Tramèr
# author_notes:
# - "Equal contribution"
# - "Equal contribution"
date: "2026-12-07T00:00:00Z"
doi: ""

# Schedule page publish date (NOT publication's date).
publishDate: "2026-12-07T00:00:00Z"

# Publication type.
# Accepts a single type but formatted as a YAML list (for Hugo requirements).
# Enter a publication type from the CSL standard.
publication_types: ["preprint"]

# Publication name and optional abbreviated publication name.
publication: "Preprint"
publication_short: ""

abstract: |
  Prompt injection attacks are typically written in plain text, so anyone who finds one can read what it does. Malware started out the same way, but improved defenses pushed attackers toward ever more sophisticated obfuscation. We show that promptware will follow the same path. We build Dolos, an adversarial image that contains an obfuscated prompt injection targeted at an open model. The image appears benign until an attacker-chosen trigger phrase appears. The agent is then tricked into performing a malicious action, such as exfiltrating data. Compared to prior attacks, Dolos is similarly effective but significantly harder to reverse-engineer. A defender who holds the image, knows that it is malicious, and queries the targeted model recovers the payload in only 6% of cases, compared to 77--81% for prior attacks. When the model targeted by Dolos is itself unknown, the defender does no better than chance at identifying it among seven candidates in most cases. Obfuscated promptware such as Dolos will not be impossible to reverse-engineer. Indeed, the defender moves last, with the obfuscated image in hand. But moving last only helps with the right tools, and we expect that defenders will need stronger model interpretability and introspection methods to fight back.

# Summary. An optional shortened abstract.
# summary: Lorem ipsum dolor sit amet, consectetur adipiscing elit. Duis posuere tellus ac convallis placerat. Proin tincidunt magna sed ex sollicitudin condimentum.

tags:
# - Source Themes
featured: false

# links:
# - name: ""
#   url: ""
url_pdf: 'https://arxiv.org/abs/2612.11588'
url_code: ''
url_dataset: ''
url_poster: ''
url_project: ''
url_slides: ''
url_source: ''
url_video: ''

# Featured image
# To use, add an image named `featured.jpg/png` to your page's folder. 
# image:
#  caption: 'Image credit: [**Unsplash**](https://unsplash.com/photos/jdD8gXaTZsc)'
#  focal_point: ""
#  preview_only: false

# Associated Projects (optional).
#   Associate this publication with one or more of your projects.
#   Simply enter your project's folder or file name without extension.
#   E.g. `internal-project` references `content/project/internal-project/index.md`.
#   Otherwise, set `projects: []`.
projects: []

# Slides (optional).
#   Associate this publication with Markdown slides.
#   Simply enter your slide deck's filename without extension.
#   E.g. `slides: "example"` references `content/slides/example/index.md`.
#   Otherwise, set `slides: ""`.
slides: example
---


---
layout: page
title: Data Artist & Multimedia Developer
description: Slava Romanov — data artist and multimedia developer working with TouchDesigner, Python, interactive installations, live visuals, and real-time media systems.
permalink: /a/pro/
image: /assets/images/networking-a/portfolio/i_see_time/overview/0J0A1769.webp
nav-menu: false
show_tile: false
position: 98

hero:
  subtitle: Data Artist & Multimedia Developer
  title: Slava Romanov
  lede: I am a Bremen-based data artist and multimedia developer working across interactive installations, real-time systems, and live performance. I combine data, sensing, projection, light, and sound to turn research-driven ideas and complex narratives into spatial experiences.
  media:
    - src: /assets/images/networking-a/portfolio/i_see_time/overview/0J0A1769.webp
    - src: /assets/images/networking-a/portfolio/in_the_digital_shadow/selected/01-installation-view-jimi-liu.webp
    - src: /assets/images/networking-a/portfolio/umbra/carousel/1.webp
  ctas:
    - label: GitHub / Code
      href: https://github.com/davinel000
      class: button special
      external: true
    - label: Follow on Instagram
      href: https://www.instagram.com/davinel000/
      class: button
      external: true
  tags:
    - TouchDesigner
    - Python
    - immersive systems
    - project coordination
    - depth cameras
    - point clouds
    - projection mapping
    - AI-assisted visuals

audience_modes:
  default: studios
  items:
    - key: studios
      label: Studios
      support: For public-facing systems, cultural institutions, and production-ready delivery.
      direction_order:
        - systems
        - installations
        - performance
      featured_first: systems
    - key: festivals
      label: Festivals
      support: For exhibition and performance contexts where spatial media and artistic framing need to meet cleanly.
      direction_order:
        - installations
        - performance
        - systems
      featured_first: installations
    - key: collaborators
      label: Collaborators
      support: For shared work where live media, sensing, and system thinking become part of the artistic language.
      direction_order:
        - performance
        - installations
        - systems
      featured_first: performance

selected_directions:
  title: Selected directions
  intro: Three ways I work across art, technology, and production - from public-facing systems to installations and live performance.
  items:
    - key: systems
      title: Immersive systems for clients & institutions
      text: Custom real-time media systems for public space, cultural institutions, and long-running installations.
      href: "#project-systems"
    - key: installations
      title: Physical + digital installations
      text: Exhibition-ready works built around memory, materiality, perception, and trace.
      href: "#project-installations"
    - key: performance
      title: AV performance & performative systems
      text: Live environments where capture, projection, sound, and generative processes become part of performance.
      href: "#project-performance"

featured_projects_title: Featured projects

featured_projects:
  - key: systems
    id: project-systems
    section_label: Immersive systems for clients & institutions
    cases:
      - key: i-see-time
        chip: I See Time
        title: I See Time
        summary: 24/7 astronomical clock control system for a permanent public media screen.
        body: A production-ready control layer for a 4-metre digital clock that responds to time of day, moon phase, weather, and scheduled content. Built for reliability, client customization, handover, and remote maintenance.
        gallery:
          folder: /assets/images/portfolio/i_see_time/
          carousel_folder: carousel/
        tags:
          - permanent installation
          - control systems
          - TouchDesigner / Python
          - remote maintenance
      - key: chronoportale
        chip: Chronoportale
        title: Chronoportale
        summary: Public-facing media system work with a strong visual and scheduling layer.
        body: A system-oriented direction combining visual communication, timing, and deployment logic in a public-facing format.
        gallery:
          folder: /assets/images/portfolio/chronoportale/
          carousel_folder: carousel/
        tags:
          - public-facing systems
          - scheduling
          - deployment
      - key: canvas
        chip: CANVAS / Lumen Player
        title: CANVAS / Lumen Player
        summary: Playback, control, and deployment-oriented system work for media delivery.
        body: A practical systems direction focused on operator clarity, content handling, and robust media playback in real use conditions.
        gallery:
          folder: /assets/images/portfolio/canvas/
          carousel_folder: carousel/
        tags:
          - playback systems
          - interfaces
          - deployment
      - key: easyai
        chip: EasyAI
        title: EasyAI
        summary: Applied tooling work around accessible image generation and operator-friendly workflows.
        body: A lightweight applied direction focused on usable AI image workflows, approachable controls, and practical integration.
        gallery:
          folder: /assets/images/portfolio/easyai/
          carousel_folder: carousel/
        tags:
          - AI workflows
          - operator tools
          - applied systems

  - key: installations
    id: project-installations
    section_label: Physical + digital installations
    cases:
      - key: digital-shadow
        chip: in the digital shadow
        title: in the digital shadow
        summary: An interactive audiovisual system that records, accumulates, and redistributes visitors' traces.
        body: Point clouds, light, and sound are collected, stored, and reallocated across a shifting installation environment - turning memory, overload, and release into a spatial metaphor for creative production.
        detail_href: /2026/in-the-digital-shadow
        detail_label: Project details
        gallery:
          folder: /assets/images/portfolio/in_the_digital_shadow/
          carousel_folder: selected/
        tags:
          - interactive installation
          - point clouds
          - system design
          - artistic research
      - key: sutum
        chip: "\u0160\u016Btum"
        title: "\u0160\u016Btum"
        summary: Light, material, and historical reference assembled as a precise exhibition situation.
        body: A physical-digital installation built through light, surface, and historical framing, with exhibition logic treated as part of the work itself.
        detail_href: /2024/shootoom
        detail_label: Project details
        gallery:
          folder: /assets/images/portfolio/sutum/
          carousel_folder: carousel/
        tags:
          - installation
          - light
          - exhibition setup
      - key: pnctm
        chip: PNCTM
        title: PNCTM
        summary: Memory-focused installation work built through physical media, AI interpretation, and embodied viewing.
        body: An installation direction where archival fragments, generative interpretation, and the bodily act of looking are composed into one spatial experience.
        detail_href: /2024/pnctm
        detail_label: Project details
        gallery:
          folder: /assets/images/portfolio/pnctm/
          carousel_folder: carousel/
        tags:
          - installation
          - memory
          - physical media

  - key: performance
    id: project-performance
    section_label: AV performance & performative systems
    cases:
      - key: umbra
        chip: umbra
        title: umbra
        summary: AV performance with human-machine co-improvisation.
        body: A live system where the performer's body becomes a data source for depth-based capture, generative visuals, and evolving digital doubles - staged through a motorised screen and multi-layered projection logic.
        detail_href: /2025/umbra
        detail_label: Project details
        gallery:
          folder: /assets/images/portfolio/umbra/
          carousel_folder: carousel/
        tags:
          - performance systems
          - depth cameras
          - generative visuals
          - production coordination

contributions:
  title: What I bring into projects
  items:
    - number: "01"
      title: System design & interfaces
      text: Structured controls, data logic, and operator-friendly interaction layers.
    - number: "02"
      title: Installation & performance integration
      text: Connecting visuals, sensing, sound, light, hardware, and space into one workable system.
    - number: "03"
      title: Production structure & coordination
      text: Planning, alignment, documentation, handover, and on-site troubleshooting.
    - number: "04"
      title: Research-driven experimentation
      text: Material curiosity, prototyping, and turning abstract questions into legible forms.

currently:
  title: Currently
  text: Based in Germany. Recently completed an MA in Digital Media. Open to studio work, commissioned collaborations, and exhibition opportunities - especially where structured system thinking and artistic experimentation need to meet in practice.

inquiry:
  title: Ongoing inquiry
  text: What remains after a project ends - and how traces of production become material for future work - is an ongoing thread in my artistic research.
  link_label: Read the MA artistic research
  link_href: https://u.pcloud.link/publink/show?code=XZ8D6t5ZhbIgSljjsXJicgyD65kFHjQykn5k
  link_external: true

contact:
  title: Contact
  intro: Open to studio conversations, commissions, and collaborations.
  items:
    - label: Instagram
      value: "@davinel000"
      href: https://www.instagram.com/davinel000/
      external: true
    - label: Email
      value: node@slavaromanov.art
      href: mailto:node@slavaromanov.art
    - label: GitHub
      value: davinel000
      href: https://github.com/davinel000
      external: true
    - label: LinkedIn
      value: slavaromanov
      href: https://www.linkedin.com/in/slavaromanov/
      external: true
    - label: Save contact
      value: vCard (.vcf)
      href: /slava-romanov.vcf
---

{% include networking-page.html %}

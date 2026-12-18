---
layout: default
title: About
---

# Armando Bañuelos

Full-stack software engineer, mostly in Python, TypeScript and data pipelines. I care about tech that does social good, and I like teaching what I learn.

{% if site.posts.size > 0 %}
## Writing

<ul class="posts">
{% for post in site.posts limit: 5 %}
  <li><time>{{ post.date | date: '%Y-%m-%d' }}</time><a href="{{ post.url | relative_url }}">{{ post.title }}</a></li>
{% endfor %}
</ul>

[all posts →](/blog/)
{% endif %}

## Projects

### Cascarita
Analytics for recreational sports: game records, team metrics and scheduling.
<span class="stack">React + TypeScript · Node.js · Sequelize · AWS RDS (MySQL) · Elastic Beanstalk</span>

### Pife
An Android app that turns music practice into a game, [built at Stanford](https://hci.stanford.edu/courses/cs194h/2019/wi/projects/Pife/).
<span class="stack">Java (Android) · Firebase</span>

## Teaching

### Uplimit <span class="muted">2023-07 → present</span>
I co-teach [Kubernetes: Managing Containers at Scale](https://uplimit.com/course/kubernetes-managing-containers-at-scale), an intro to deploying, networking, scaling and securing services on Kubernetes.

### Stanford AI Professional Program <span class="muted">2019-09 → present</span>
I build course autograders, containerize student dev environments and facilitate cohorts for the [Stanford AI Professional Program](https://online.stanford.edu/programs/artificial-intelligence-professional-program). Courses:
[CS221](https://stanford-cs221.github.io/autumn2023/),
[CS224N](https://web.stanford.edu/class/cs224n/),
[CS224W](https://web.stanford.edu/class/cs224w/),
[CS229](https://cs229.stanford.edu/),
[CS234](https://web.stanford.edu/class/cs234/),
[CS236](https://deepgenerativemodels.github.io/),
[CS330](https://cs330.stanford.edu/).

## Education

B.S., Stanford University, 2015–2019

## Off the clock

I mix, master and produce music with friends as [A Poor Service](https://open.spotify.com/artist/2EJwdl0SBc4l3TfmoWmTkD). Music videos: [one](https://www.youtube.com/watch?v=9sZtO7fsDFc), [two](https://www.youtube.com/watch?v=TZJKkMlGnMA).

I'm also a dog dad to Simba.

![Simba the dog](/assets/img/simba.png){: width="360" }

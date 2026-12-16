---
layout: about
title: about
permalink: /
subtitle: Project Manager and Quantitative Analyst, New York University

profile:
  align: right
  image: prof_pic.jpg
  image_circular: false # crops the image to make it circular
  more_info: >
    <p>708 Broadway</p>
    <p>New York, NY</p>

selected_papers: false # off because the full lists of papers are written out at the bottom of this file
social: true # includes social icons at the bottom of the page

announcements:
  enabled: false # includes a list of news items
  scrollable: true # adds a vertical scroll bar if there are more than 3 news items
  limit: 5 # leave blank to include all the news in the `_news` folder

latest_posts:
  enabled: false
  scrollable: true # adds a vertical scroll bar if there are more than 3 new posts items
  limit: 3 # leave blank to include all the blog posts
---

I am a quantitative researcher at New York University, where I am also completing an M.S. in Data Science. My current work focuses on criminal justice fines and fees, and on missing data in national arrest records.

At NYU, I build and maintain data pipelines for 12 federal economic, health and policy datasets. I also coordinate a team of professors, statisticians and graduate students on an NIH study that uses causal inference to estimate the impact of a fiscal policy change. To study gaps in FBI arrest data, I built a [simulation framework](https://github.com/kaleyjoss/ucr-imputation) that benchmarks five imputation methods.

Before NYU, I was a research specialist at Rutgers and Princeton, where I ran fMRI data collection and built processing pipelines for imaging, smartphone and survey data. I hold a B.A. in Economics from the University of Washington.

<!-- The two lists below are built automatically. To add or edit papers, change the files in _bibliography/, not this page. -->

<!-- "clear: both" starts the lists below the photo, so both line up at full width -->
<h2 id="working-papers" style="clear: both"><a href="{{ '/working-papers/' | relative_url }}" style="color: inherit">working papers</a></h2>

<div class="publications">

{% bibliography --group_by none --file working_papers.bib %}

</div>

<h2 id="publications"><a href="{{ '/publications/' | relative_url }}" style="color: inherit">publications</a></h2>

<div class="publications">

{% bibliography --group_by none %}

</div>

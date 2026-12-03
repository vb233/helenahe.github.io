---
layout: page
permalink: /cv/
title: CV
description: Download my CV using the icon below, or preview it on this page.
nav: true
nav_order: 6
---

{% assign cv_url = '/assets/pdf/HH01-CV(general).pdf' | relative_url %}

<p>
  <a href="{{ cv_url }}" target="_blank" rel="noopener noreferrer" title="Download CV">
    <i class="fa-solid fa-file-pdf fa-2x"></i> Download CV (PDF)
  </a>
</p>

<object data="{{ cv_url }}" type="application/pdf" width="100%" height="800px">
  <p>
    Your browser can't display the PDF here.
    <a href="{{ cv_url }}" target="_blank" rel="noopener noreferrer">Click here to download my CV</a> instead.
  </p>
</object>

---
layout: page
title: About
icon: fas fa-info-circle
order: 8
permalink: /about/
---

<p>I'm <strong>Manisha Shetty</strong>, a Python developer in London. I design and build business-critical trading and risk systems for fixed income and commodities, from straight-through processing to risk reporting.</p>

<p>FinBytes is where I write things up properly, mostly for my own understanding and partly so others can skip the hard way.</p>

<h3>What's here</h3>

<ul>
  <li><a href="{{ '/notes/' | relative_url }}"><strong>Deep Dives</strong></a>: how Python really works under the hood, including the GIL and concurrency, reference counting and garbage collection, descriptors, the MRO and the import system. There are also quick refreshers on counterparty risk and XVA, regulation and infrastructure.</li>
  <li><a href="{{ '/python/' | relative_url }}"><strong>Python</strong></a> and <a href="{{ '/design/' | relative_url }}"><strong>Design &amp; Reliability</strong></a>: practical references on testing, async, data handling and building systems that stay up.</li>
  <li><a href="{{ '/math-finance/' | relative_url }}"><strong>Math / Finance</strong></a>: the finance behind the code, such as P&amp;L explain and attribution.</li>
  <li><a href="{{ '/quant-lab/' | relative_url }}"><strong>Quant Lab</strong></a>: write-ups of the ideas behind the apps below.</li>
  <li><a href="{{ '/cheatsheets/' | relative_url }}"><strong>Cheatsheets</strong></a>: short PDF quick references for Python, pandas, C#, C++, pytest, Git, Redis, design patterns and reliability.</li>
</ul>

<p>Everything here is for learning and illustration. Nothing on this site is investment advice.</p>

<h3>QuantLabs</h3>

<p><a href="https://quantlabs.streamlit.app/">QuantLabs</a> is my collection of around 30 Streamlit apps covering risk, portfolio and market analytics, backed by around 500 automated tests that run in CI on every push. Its home page is my résumé. The first load can take around 30 seconds while the app wakes up.</p>

<h3>How it's built</h3>

<p>FinBytes is a Jekyll site (Chirpy theme) deployed to GitHub Pages by GitHub Actions on every push, and written with an AI-assisted workflow. The source for both projects is on <a href="https://github.com/mish-codes">GitHub</a>.</p>

<p>Elsewhere: my story blog lives at <a href="https://wisebytesblog.wordpress.com/">wisebytesblog.wordpress.com</a>.</p>


---
layout: page
title: "Email Login, Webmail Login and Troubleshooting Guides"
description: "Browse practical Windstream email login, webmail access, and troubleshooting articles."
permalink: /
---

<section class="hero">
  <p class="eyebrow">Email access resource</p>
  <h1>Find clear guidance for email access</h1>
  <p>Explore practical walkthroughs for signing in, using webmail, and investigating common access problems. Choose one of the three topic areas below to find a guide relevant to your situation.</p>
</section>

<div class="category-grid">
  <a class="category-card" href="{{ '/categories/email-login/' | relative_url }}">
    <span>01</span>
    <h2>Email Login</h2>
    <p>Sign-in steps, account details, and mailbox access basics.</p>
  </a>

  <a class="category-card" href="{{ '/categories/webmail-login/' | relative_url }}">
    <span>02</span>
    <h2>Webmail Login</h2>
    <p>Browser-based mailbox navigation and everyday webmail use.</p>
  </a>

  <a class="category-card" href="{{ '/categories/troubleshooting/' | relative_url }}">
    <span>03</span>
    <h2>Troubleshooting</h2>
    <p>Practical checks for login errors, loading issues, and recovery.</p>
  </a>
</div>

<section class="search-panel">
  <h2>Search all guides</h2>
  <label for="article-search">Enter a topic or phrase</label>
  <input id="article-search" type="search" placeholder="Try password reset or browser error">
  <div id="search-results" aria-live="polite"></div>
</section>

<section class="all-articles">
  <h2>All Windstream Email Guides</h2>
  <p>Browse the complete collection of available email login, webmail, and troubleshooting guides.</p>

  {% assign all_articles = site.pages | where_exp: "item", "item.path contains 'articles/'" | where: "layout", "article" | sort: "title" %}

  <p class="article-count">
    Total articles: {{ all_articles.size }}
  </p>

  {% if all_articles.size > 0 %}
    <div class="article-list">
      {% for article in all_articles %}
        <article class="article-list-item">
          <h3>
            <a href="{{ article.url | relative_url }}">
              {{ article.title }}
            </a>
          </h3>

          {% if article.description %}
            <p>{{ article.description }}</p>
          {% endif %}

          {% if article.category %}
            <span class="article-category">{{ article.category }}</span>
          {% endif %}
        </article>
      {% endfor %}
    </div>
  {% else %}
    <p>No articles were found. Please check the article folder and Jekyll configuration.</p>
  {% endif %}
</section>

<section class="info-panel">
  <h2>About this website</h2>
  <p>Read how this website presents its information, what it does and does not provide, and how readers should use these guides.</p>
  <a class="text-link" href="{{ '/independent-information-provider/' | relative_url }}">Read the information provider page →</a>
</section>

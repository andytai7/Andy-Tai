---
layout: default
permalink: /blog/
title: Blog
description: Notes on federated learning, clinical AI, evaluation metrics, and research practice.
nav: true
nav_order: 6
---

<div class="post">
  <header class="blog-header-clean">
    <h1>Writing</h1>
    <p>Notes on federated learning, clinical AI, evaluation metrics, and research practice.</p>
  </header>

  <ul class="post-list">
    {% for post in site.posts %}
      {% assign read_time = post.content | number_of_words | divided_by: 180 | plus: 1 %}
      {% assign year = post.date | date: "%Y" %}
      {% assign tags = post.tags | join: "" %}
      {% assign categories = post.categories | join: "" %}

      <li>
        {% if post.thumbnail %}
          <div class="row">
            <div class="col-sm-9">
        {% endif %}
        <h2 class="post-list-title">
          {% if post.redirect == blank %}
            <a class="post-title" href="{{ post.url | relative_url }}">{{ post.title }}</a>
          {% elsif post.redirect contains '://' %}
            <a class="post-title" href="{{ post.redirect }}" target="_blank">{{ post.title }}</a>
          {% else %}
            <a class="post-title" href="{{ post.redirect | relative_url }}">{{ post.title }}</a>
          {% endif %}
        </h2>
        <p>{{ post.description }}</p>
        <p class="post-meta">
          {{ read_time }} min read &nbsp; &middot; &nbsp; {{ post.date | date: '%B %d, %Y' }}
          {% if post.external_source %}
            &nbsp; &middot; &nbsp; {{ post.external_source }}
          {% endif %}
        </p>
        <p class="post-tags">
          <a href="{{ year | prepend: '/blog/' | relative_url }}"><i class="fa-solid fa-calendar fa-sm"></i> {{ year }}</a>
          {% if tags != "" %}
            {% for tag in post.tags %}
              <a href="{{ tag | slugify | prepend: '/blog/tag/' | relative_url }}"><i class="fa-solid fa-hashtag fa-sm"></i> {{ tag }}</a>
            {% endfor %}
          {% endif %}
          {% if categories != "" %}
            {% for category in post.categories %}
              <a href="{{ category | slugify | prepend: '/blog/category/' | relative_url }}"><i class="fa-solid fa-tag fa-sm"></i> {{ category }}</a>
            {% endfor %}
          {% endif %}
        </p>
        {% if post.thumbnail %}
            </div>
            <div class="col-sm-3">
              <img class="card-img" src="{{ post.thumbnail | relative_url }}" style="object-fit: cover; height: 90%" alt="{{ post.title }}">
            </div>
          </div>
        {% endif %}
      </li>
    {% endfor %}

  </ul>
</div>

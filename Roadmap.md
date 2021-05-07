Welcome to the media-literacy wiki!

This page will discuss the current planned items.

## Problem Statement

## Goal

The goal would be to create a platform where one can see media reports from all sources in one place, especially those who have opposite ideology. Which side you agree more? Read stories from both sides, and you decide!

## Technical architectures 

1. Scraper - the important goal is not to scrape duplicate content, so we need some *pointer mechanism*. Driver - probably golang for better performance and simpler developer-friendly language.
1. Storage - S3, because it's cheap
1. Publisher and subscriber - we haven't decide if we really need a pub-sub model, but this is the best idea we have for now.
1. Reader platform - initial plan is a Facebook page. Still, it could be a webpage, or a mobile client.

## Exploration

To get a sense of what we will be dealing. The most important two parts - scraper and reader platform.

### Explore scraping - a sense of the news source

Fetch some posts from a curated collection of news sources. Any limitation that we weren't aware of? What do these news look like?

### Explore reader platform - what may the community / audience look like?

Let's look at Facebook SDK. Is it possible to achieve what we imagine?
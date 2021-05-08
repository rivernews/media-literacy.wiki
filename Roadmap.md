Welcome to the media-literacy wiki!

This page will discuss the current planned items.

## Problem Statement

We see the division between US and China government is enlarging, but not necessarily for the people from both countries. There should be more possibilities for mutual understanding when it comes to individuals. 

We the people with our free mind, have the rights to decide what information source we intake, the right to have an opinion. That's why I believe in people from both sides understanding each other, even if they are so different in many ways, there's always a common ground, there're always something that we share.

It is the information that influences our opinion so much. The first step before we get to mutual understanding, is acknowledging our opinions are biased, the information sources we ingest daily are biased, seeing the power dynamic behind these different information sources, the sponsors and stakeholders behind them. Then read the information from various sources, and judge by yourself.

We need a platform that accommodates diverse news media groups that includes both sides' perspectives and views. I mainly use Facebook for news, but I can't see China local news there. No China local media groups has official account on Facebook, and I feel the lack of these voices are part of the reason the division enlarges.

The foundation of media literacy is having access to various standpoints and news sources. How can we let people from both countries (US and China, or the democratic world versus China) have access to them? How can we allow people from both sides learn what life looks like in each country, and given a same event or topic, what perspectives, stories and rationale the other side may have?

## Goal

The goal would be to create a platform where one can see media reports from all sources in one place, especially those who have opposite ideology. Which side you agree more? Read stories from both sides, and you decide!

We'll select a curated collection of news sources to start. They are some of the most popular media, national or regional, among the people. For state-sponsored media groups which represent the country's official opinion, we may want to exclude them or label them, since our aim is not the high level politics between countries, but rather the news that are closest to people's mind. 

## Technical architectures 

1. Scraper - the important goal is not to scrape duplicate content, so we need some *pointer mechanism*. Driver - probably golang for better performance and simpler developer-friendly language.
1. Storage - S3, because it's cheap
1. Publisher and subscriber - we haven't decide if we really need a pub-sub model, but this is the best idea we have for now.
1. Reader platform - initial plan is a Facebook page. Still, it could be a webpage, or a mobile client.

## Exploration

To get a sense of what we will be dealing. The most important two parts - scraper and reader platform.

### Explore scraping - a sense of the news source

Fetch some posts from a curated collection of news sources. Any limitation that we weren't aware of? What do these news look like?

But first, pick a golang scraper 
- Better to have great support at html selector and easy to parse the structure.

### Explore reader platform - what may the community / audience look like?

Let's look at Facebook SDK. Is it possible to achieve what we imagine?
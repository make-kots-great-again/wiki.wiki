---

## Table of contents
 
1. [Lighthouse](#Lighthouse)
2. [Performance score](#Performance-score)
3. [Accessibility score](#Accessibility-score)
4. [Best practices score](#Best-practices-score)
5. [SEO score](#SEO-score)
6. [PWA score](#PWA-score)
7. [Lighthouse report](#Lighthouse-report) 

---


## Lighthouse
 
Lighthouse is a website audit tool that run web pages through a series of audits and tests. In other words, it evaluates precisely the factors with the strongest impact on the user experience (page load time, accessibility etc...).

<h3 align="center">
  <a>
    <img src="./img/lightHouse.PNG" width="800" height="200" alt="security report">
  </a>
</h3>

It generates separate scores for different aspects on a web page, like:

* SEO
* rundown of best practices
* accessibility
* performance
* PWA

The scores are colored according to these ranges:
- 0 - 49 (red): Poor
- 50 - 89 (yellow): Needs improvement
- 90 - 100 (green): Good

To provide a good user experience, it's often advised to strive for a score above 90.

The following is an overview of each section and how we interpreted these scores.

## Performance score

<h3 align="center">
  <a>
    <img src="./img/lighthouse1.png" width="600" height="820" alt="security report">
  </a>
</h3>

The above is the performance scorecard, which is made up of six metrics:

- **First Contentful Paint**: It marks the time at which the first text or image is painted.
- **Speed Index**: It shows how quickly the contents of a page are visibly populated.
- **Largest Contentful Paint**: It marks the time at which the largest text or image is painted.
- **Time to Interactive**: It is the amount of time it takes for the page to become fully interactive.
- **Total Blocking Time**: It is the sum of all time periods between First Contentful Paint and Time to Interactive.
- **Cumulative Layout Shift**: It measures the movement of visible elements within the viewport.


## Accessibility score

The image below is the accessibility scorecard, which displays accessibility opportunities. Here it shows one **Names and labels** improvement recommendation and one suggestion for **contrast colors**.

<h3 align="center">
  <a>
    <img src="./img/lighthouse2.png" width="570" height="420" alt="security report">
  </a>
</h3>

This is a list of passed audits:

<h3 align="center">
  <a>
    <img src="./img/lighthouse3.png" width="680" height="420" alt="security report">
  </a>
</h3>

## Best practices score

<h3 align="center">
  <a>
    <img src="./img/lighthouse4.png" width="680" height="370" alt="security report">
  </a>
</h3>

The above is the best practices scorecard, which checks opportunities to improve the overall code health of webpages.
It points out one issue: Missing source maps for large first-party JavaScript.

The passed audits show what other things are verified against best practices:

<h3 align="center">
  <a>
    <img src="./img/lighthouse5.png" width="660" height="700" alt="security report">
  </a>
</h3>

## SEO score

The image below is the search engine optimization scorecard, which checks whether the page is optimized for search engine results ranking.

<h3 align="center">
  <a>
    <img src="./img/lighthouse6.png" width="660" height="600" alt="security report">
  </a>
</h3>

These are criteria used by Lighthouse:

<h3 align="center">
  <a>
    <img src="./img/lighthouse7.png" width="580" height="450" alt="security report">
  </a>
</h3>

## PWA score

The image below is the progressive web app scorecard, which provides insights and feedback on a web app for PWA features. It provides a set of metrics to help build a PWA for the full application-like experience.

<h3 align="center">
  <a>
    <img src="./img/lighthouse8.png" width="750" height="830" alt="security report">
  </a>
</h3>


## Lighthouse report

[![Netlify Status](https://api.netlify.com/api/v1/badges/aabf3813-34ac-41ac-9281-e0755ea5e502/deploy-status)](https://app.netlify.com/sites/lighthouse-metrics/deploys)

Lighthouse report available [here](https://lighthouse-metrics.netlify.app/ "lighthouse report")
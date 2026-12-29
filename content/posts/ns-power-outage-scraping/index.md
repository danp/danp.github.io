---
title: "Six years of scraping Nova Scotia Power outages"
images: ["outage-heatmap.png"]
summary: "A look at some historical outage data, six years on."
date: 2026-12-29
---

I like understanding how data changes over time, especially for things that are only meant to show the current state of things.

An example of that is the [Nova Scotia Power outage map](https://outagemap.nspower.ca/external/default.html).

> **A note on wording:** I mostly use "outage" here since that's the term the map uses, but ["failure" is probably more correct](https://www.halifaxexaminer.ca/morning-file/power-failure-vs-power-outage-the-etymological-history-of-corporate-spin/#V1).

It shows current outages with estimated customers impacted, restoration time, and so on, but gives no historic info about outages. Want to see what caused the outage that took out your power last week? Or see recent outages on the Halifax peninsula? The outage map doesn't help there.

Just over six years ago, inspired by [Simon Willison's coining of "Git scraping"](https://simonwillison.net/2020/Oct/9/git-scraping/), I started scraping the outage map data and saving it.

Every ten minutes, [a program](https://github.com/danp/nspoweroutages) takes a full snapshot of what the outage map shows and saves it. Each snapshot is saved separately so it's then possible to see what's changed over time. The map data itself updates every ten minutes, as stated on the map page, so as long as my program runs every ten minutes it should save everything the map showed.

Here's a heatmap of peak customers out per day since the start of 2021:

{{< figure alt="Heatmap of peak customers out per day province-wide" caption="Province-wide peak customers out per day" src="outage-heatmap.png" >}}

A couple things stand out.

First, I've had some outages myself! There are gaps when my program wasn't running.

It's also pretty easy to see some big outage events, such as:

* [January storms](https://www.canada.ca/en/environment-climate-change/services/top-ten-weather-stories/2022.html#toc11) in early 2022
* [Hurricane Fiona](https://www.canada.ca/en/environment-climate-change/services/top-ten-weather-stories/2022.html#toc2) in September 2022
* [Hurricane Lee](https://www.canada.ca/en/environment-climate-change/services/top-ten-weather-stories/2023.html#toc7) in September 2023
* [High winds](https://www.nspower.ca/about-us/press-releases/2025/12/20/crews-restoring-power-after-high-winds-hit-the-province) in December 2025
* [Heavy snow](https://www.nspower.ca/about-us/press-releases/2026/01/19/nova-scotia-power-activated-emergency-operations-centre) in January 2026

The numbers above come from the province-wide "Active Outages" and "Affected Customers" summary numbers shown on the map page.

## Breaking down by region

Individual outages have a primary location and shapes, which are shown on the map. That means we can break down outages by region, for example.

Unfortunately, outages are only identified in the data by their location. That does mean an outage could appear in one place in a snapshot, change location in the next, and be counted as two outages. Any outage counts or customer impacts should be considered estimates but are still useful for finding trends.

Here's the same chart but based on outage location inside [Halifax Regional Centre](https://www.halifax.ca/about-halifax/regional-community-planning/community-plan-areas/regional-centre-plan-area):

{{< figure alt="Heatmap of peak customers out per day in the Halifax Regional Centre" caption="Halifax Regional Centre peak customers out per day" src="regional-centre-heatmap.png" >}}

Outages could be included that spanned outside the boundary, and outages could be excluded that reached inside the boundary.

Still, we see some different standout days, including a few [clustered incidents](https://www.nspower.ca/about-us/articles/details/articles/2026/12/16/what's-going-on-in-halifax) in December 2026 involving failed equipment, high winds, and a birthday balloon. The Regional Centre's peak customers out so far in 2026 came on December 6 when the Kempt Road substation failure happened.

## Evolution of individual outages

Having history of individual outages lets us track their appearance on the map, any changes, and their eventual disappearance when they're resolved.

Here's the timeline for the two largest outages that popped up as part of that Kempt Road substation failure:

| Time | First outage · customers out | Second outage · customers out |
|---|---:|---:|
| 4:45 p.m. | 13,807 | 5,726 |
| 4:55 p.m. | 13,807 | 1,742 |
| 5:04–6:35 p.m. | 13,807 | Gone from map |
| 6:45 p.m. | 9,139 | — |
| 6:55 p.m. | 2,407 | — |
| 7:05 p.m. | Gone from map | — |

The report says "close to 20,000" customers lost power at 4:30 p.m. The outage was 19 minutes for 5,729 and the rest were restored after 2 hours and 22 minutes, at 6:52 p.m.

We can see the smaller outage disappeared from the map a bit after it appeared and the larger outage did indeed stay around until right around when Nova Scotia Power said it was resolved.

Since the outage map data updates every ten minutes there can be some delay between restoration and the data reflecting that.

## Outages over time

Lee made landfall in Nova Scotia on September 16, 2023 and caused many outages across Nova Scotia lasting into the following days. Here's a timelapse showing the impact in the Regional Centre. Notice how the number of smaller outages goes up while the number of affected customers goes down.

{{< lee-map >}}

## Conclusion

Shortly after I got the scraping going, CBC Nova Scotia [published an article](https://www.cbc.ca/news/canada/nova-scotia/nova-scotia-power-outages-tracking-1.5868628) about how they had people check the outage map "nearly every day of the year."

It's pretty satisfying to have been doing that every ten minutes for six years!

_Disclosure: coding agents helped me with analysis and chart/video generation but all prose was written by me._

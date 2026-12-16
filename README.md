# Spotify Listening Analytics

**Power BI** · Music streaming and listener behavior

This report connects two aspects of Spotify listening history — the range of music played and the frequency of repeat listening. The overview compares albums, artists, and tracks over time. The listening patterns page breaks playback activity down by hour and weekday, then compares track frequency with average listening time.

## Dataset

| Attribute | Description |
|---|---|
| Source | Spotify streaming history |
| Level of detail | Individual playback events associated with a track, artist, album, platform, and time |
| Volume | Tens of thousands of plays in the Android view alone, spanning multiple years |
| Platforms | Android, Cast to Device, iOS, Mac, Web Player, and Windows |
| Time dimensions | Year, day of week, weekday or weekend, and hour of day |

## Listening overview

The overview uses the same layout for albums, artists, and tracks. Each panel pairs a count of the music played with a ranking based on playback frequency. A repeated play contributes to the ranking without introducing a new title.

| KPI | Power BI visual |
|---|---|
| Distinct albums, artists, and tracks played | KPI cards and annual area charts |
| Latest-year count, prior-year count, and percentage change | Comparison cards with sparklines |
| Weekday and weekend shares | Donut charts |
| Most played albums, artists, and tracks | Ranked horizontal bar charts |

![Spotify overview with platform and year slicers, annual trends, weekday and weekend shares, and music rankings](screenshots/listening-overview.webp)

## Listening patterns

A **matrix heatmap** maps hours to rows and weekdays to columns. Conditional formatting shows the concentration of plays in each time slot, while data bars summarize hourly totals across the week.

A **scatter plot** positions tracks by average listening time in minutes and play frequency. Two sliders adjust the reference lines, and color highlights tracks that meet both thresholds.

![Listening patterns page with an hourly heatmap, data bars, and a scatter plot with adjustable thresholds](screenshots/listening-patterns.webp)

Platform and year slicers appear on both pages. The screenshots show the Android selection across all years.

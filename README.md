# YouTube Trending High-Views Prediction

End-to-end documentation and visual summary for the `youtube-trending-ml` pipeline (`RandomForestClassifier`, median threshold: `10,748,902` views, test accuracy: `97.55%` on `4,000` test samples, F1-score: `0.98`).

## Charts Overview

### 1. Histogram (`log_views_histogram.png`)
- **Built on:** `log_views` from the cleaned sample (`20,000` rows) produced by `plot_charts.py`.
- **Axes:** X-axis = `log_views` (log-transformed `view_count`), Y-axis = video count/frequency.
- **Relationship:** Compresses extreme viral spikes so view distribution can be read cleanly instead of being squashed by outliers.
- **Takeaway:** Shows the baseline spread and confirms the median threshold (`10,748,902` views) sits in a dense, well-separated region.

![Histogram](log_views_histogram.png)

### 2. Line Plot (`trending_views_over_time.png`)
- **Built on:** Monthly grouped mean views (`groupby(date.dt.to_period("M"))["views"].mean()`) from `plot_charts.py`.
- **Axes:** X-axis = time (`YYYY-MM` months), Y-axis = average `view_count`.
- **Relationship:** Tracks how average trending reach shifts across months.
- **Takeaway:** Highlights seasonal spikes, momentum changes, and whether high-view periods are consistent or event-driven.

![Line Plot](trending_views_over_time.png)

## Three Commits Summary
- **Commit 1:** Add exploratory analysis summary and updated chart scripts
- **Commit 2:** Deduplicate cleaned sample before saving in `clean_data.py`
- **Commit 3:** Verify Random Forest training pipeline and keep working tree clean

## Academic Note
Accuracy is `97.55%` on `4,000` test samples, though the features (`likes`, `comment_count`, `engagement_rate`) reflect post/during-publication engagement metrics rather than pre-publish metadata.

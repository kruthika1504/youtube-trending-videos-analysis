# YouTube Trending Videos Analysis (India)

Analysis of trending YouTube videos in India using Python, Excel and Power BI.

## Dataset
- Source: [Trending YouTube Video Statistics (Kaggle)](https://www.kaggle.com/datasets/datasnaek/youtube-new), file `INvideos.csv`
- Raw data: 37,352 rows and 16 columns

## Data Cleaning
- Removed 4,263 duplicate rows, leaving 33,089 rows
- Filled 561 missing descriptions with "No description"
- Converted `trending_date` and `publish_time` to date format
- Mapped `category_id` numbers to category names using the category JSON file

## Key Findings
- Entertainment has the most trending videos (14,764, about 45% of the data).
- Among larger categories, Music has the highest average views (about 2.5M).
- Gaming (about 3.6M) and Movies (about 3.2M) have the highest average views, but they have only 55 and 10 videos, so these averages are less reliable.
- Science & Technology (6.07), Comedy (5.09) and Education (4.89) have the highest like rates (likes per 100 views), while Entertainment has a low like rate (0.64).

## Chart
![Trending Videos by Category](trending_by_category.png)

## Excel Analysis
- Built a pivot table of video count and average views by category (`YouTube_Trending_Analysis.xlsx`)
- Added a combo chart: video count (columns) and average views (line)

## Power BI Dashboard
- Built with DAX measures: Total Videos, Average Views and Like Rate (total likes ÷ total views)
- Includes KPI cards, a videos-by-category bar chart, a like-rate chart and a category slicer
- File: `YouTube_Trending_Dashboard.pbix`

![Dashboard](dashboard.png.png)

## Tools
Python, pandas, matplotlib, Excel, Power BI, Google Colab

## Files
- `Youtubeanalysis.ipynb`: full analysis notebook
- `trending_by_category.png`: chart of trending videos by category
- `YouTube_Trending_Analysis.xlsx`: Excel pivot table and chart
- `YouTube_Trending_Dashboard.pbix`: Power BI dashboard

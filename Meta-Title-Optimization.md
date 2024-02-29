The Idea: You can increase traffic without higher rankings if you can improve your clickthrough rates (CTR) from search. And the title tag of the page is a big factor in CTRs because it’s usually the link in search results. Compelling titles get clicked.

If you can identify which of your pages has a lower than expected CTR based on it’s ranking, you’ll know exactly which title tags to improve…

The Data Sources: Google Search Console (GSC) and Google Analytics (GA4) We’ll get the clickthrough rates and rankings (Average Position) from GSC. But that tool doesn’t show title tags. So we’ll get the title tags from GA4 and then merge the two data sources.

    From the GSC Search Results report, make sure all four metrics are turned on: Total clicks, Total impressions, Average CTR and Average position

    Create a Query filter to exclude branded (company name) queries

    Create a Page filter to show just the URLs that contain “blog” (assuming we’re working on our SEO for content marketing)

    Export to a CSV file. It will actually give you a ZIP file containing several files. You just want Pages.csv.

    Open it and remove the rows for which the page has zero clicks. There should be plenty of data left over.

    Rename it gsc_pages.csv.

    From GA4’s Pages and screens report, set the primary dimension (the drop down above the first column) to “Page title and screen class”
    Click the ‘+’ sign next to that dropdown to add a secondary dimension. Select “Page path and screen class”
    Export the report to a CSV file. Open the file and delete the first nine rows, which are comments. No need to confuse the AI. Note: you actually don’t need any metrics here, so you can delete all but the first two columns!
    Rename it ga_titles.csv

The Prompts: Again, we’ll use Chat GPT-4 in Advanced Data Analysis mode, which allows us to upload the data and do a bit of AI powered SEO.
    I’m giving you Google Search Console data showing the search performance of a URL. I’m also giving you Google Analytics data showing the title tags for each of those URLs. [upload both gsc_queries.csv and ga_titles.csv]Remove all non-English titles. Merge the two datasets. Provide a link to download.

As before, we’ll open the new file and check the data. Look good? Good. Next comes the money prompt. This is the prompt that should give us the insights.
    You are an SEO, skilled at analyzing search performance. You are also an expert in the psychology of clickthrough rates and maximizing engagement within SERPs.Which of the pages has lower than expected CTR based on its average search position?
The idea: Your blog has 100’s of missed opportunities to link between related pages. Fixing that could improve your search performance by passing more authority between your pages, especially when the links are between pages that are topically relevant. And it keeps visitors flowing through your site.

The Data Source: Google Analytics (GA4)
The Engagement > Pages and Screens report has everything we need.

Click the pencil to customize the report, adding metrics that show both traffic and engagement. Here I’m using Sessions, Users, Average engagement time, Engaged sessions and Conversions. Then set a nice long date range and a filter to just show rows where the “Page path” contains “blog” (or whatever directory you use for your content program)

It should look something like this. Export to CSV.

A screenshot indicating where to export the Pages and Screens report in GA4

Check the data. Remove those first lines of comments and anything strange. Next we’ll use prompts to enrich the data with topics for each article.

The Prompts:
First, give it the data.

You are a digital marketing analyst and expert at making data-driven recommendations. This data shows marketing articles, their search performance, titles and topics. Can you analyze?
First, we’ll let AI categorize, which is one of it’s superpowers. You can ask it to categorize the articles into marketing topics, or better yet, provide it with the topics from your content strategy.

Categorize the articles into the following marketing topics, inferring the topic from their titles.
[add a list of your topics]
Provide link to download
Check the data and start the cleanup. There is very likely a noisy dataset with “page not found” URLs, blog categories, non-English title tags, etc. You can do this manually or through further prompting. If you see that there are many rows for the same URL, try this prompt.

Merge rows with the same URLs into a single row, using a representative title tag for each.
All cleaned up? Finally, we’ll ask for internal linking opportunities.

Generate a list of internal linking opportunities,
mapping together articles of similar topics,
where the page with the link has high traffic and the target page has high engagement.
A screenshot of a table with the text "The AI recommends links from high-traffic URLs to high-engagement URLs within the same topics/categories.

The recommendations look solid. If you want a bunch, ask for a downloadable list.

Provide a link to download 20 such recommendations.
You’ll need to go through the content and add the links into the content. Or if you use a WordPress plugin or similar widget to recommend articles, you can add them there. Article recommendations are a standard feature in blog design.

We just did a little AI powered internal linking, which is good for visitors and good for SEO.
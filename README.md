[Chrome Extension Review Scraper](https://apify.com/exporter24/chrome-extension-review-scraper?fpr=data)

Input URL of Instagram user (profile) page, like these format:

```
https://www.tiktok.com/@insidr.ai
```

Array of emails will be returned:

```
"email": [
    "info@i****r.ai"
]
```

Note:

1. We will only get email from public sources.
For example, if someone has left their email address in their tiktok bio or has provided links to their YouTube, Linktree and etc., we will follow those links to retrieve the publicly available email addresses.
2. The crawler will continuously search deeply for this information.
However, it is also possible that may not find any email addresses.
In the event that no email addresses are retrieved, **you will still be charged** as the crawler cost the same.
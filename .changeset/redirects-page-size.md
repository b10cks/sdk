---
'@b10cks/client': patch
---

`getRedirects` asks for 1000 redirects per page, the most the API returns, when it loads every page. A list of 1,300 redirects takes 2 requests instead of 26. An explicit `per_page` still wins, and `allPages: false` keeps the API's own page size.

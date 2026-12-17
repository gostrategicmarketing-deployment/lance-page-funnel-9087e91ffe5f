# Lance Book-A-Call page funnel

Dashboard: https://gostrategicmarketing-deployment.github.io/lance-page-funnel-9087e91ffe5f/

Data feed (JSON, refreshed daily, no personal data):
https://gostrategicmarketing-deployment.github.io/lance-page-funnel-9087e91ffe5f/data.json

To use it with an AI assistant (Claude, ChatGPT, etc.), give it the data feed URL and ask your question,
e.g. "Read <feed URL>. What is the show rate on college.legetty.com/meta2?"

- `pages`: one row per landing page: views, booked, held, showed, no-show, unmarked, cancelled, sales, revenue, booking_rate, show_rate, conversion_rate.
- `bookings`: every setter-call booking: booked date, call date, page, status, sale date and revenue, ad (utm_term).
- `sales`: every matched program sale with its page.
- `window`: the booking dates covered; `pulled`: when the data was fetched.

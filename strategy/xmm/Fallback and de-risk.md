**[Fallback and de-risk]**
<br><br>**unusable when**  
<br>1. its venue has an order channel down or its kill switch on.
<br>2. its book is invalid or older than stale_ms.
<br>3. the feed-lag gate holds its venue.
<br>4. its balance or margin cannot cover the hedge.
<br>5. it failed max_hedge_failures times within failure_window_ms.

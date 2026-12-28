**[Hedging]**
<br><br><br> How HedgeExecutor actually submits hedge orders.
<br><br>1. exposure 
<br>>> unhedged = quote position + hedge position + fallback position  
<br><br>2. when a hedge goes out 
<br>>> Rounded-down |unhedged| meets the minimum lot, quantity, and notional requirements.
<br><br>3. hedge order 
<br>>>

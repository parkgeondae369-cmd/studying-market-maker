**[Hedging]**
<br><br><br> How HedgeExecutor actually submits hedge orders.
<br><br>**1. exposure** 
<br>>> unhedged = quote position + hedge position + fallback position
<br><br>**2. when a hedge goes out** 
<br>>> Rounded-down |unhedged| meets the minimum lot, quantity, and notional requirements.
<br><br>**3. hedge order** 
<br>>> IOC : Immediately executes against available liquidity and cancels any unfilled quantity
<br><img width="200" alt="image" src="https://github.com/user-attachments/assets/53afc5f1-cc9d-4d83-a809-30eb2b73964b" />
<br><img width="200" alt="image" src="https://github.com/user-attachments/assets/7a339bbf-4890-4278-ab4c-90961ad066dc" />
<br>>>bps : hedge_tolerance_bps.
<br><br>**4. smaller remainder.**
<br>>>waits for the next fill, within max_unhedged
<br><br>**5.inflight**
<br>>>one hedge at a time, including one sent and not yet acknowledged
<br><br>**6.sizing**
<br>>>calculates the hedge size from the current unhedged position
<br><br>**7.reconciling**
<br>>>no hedge while a venue reconciles, nor after a start until all venues have replayed their executions
<br><br><br>


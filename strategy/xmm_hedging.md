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


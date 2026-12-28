 **1. xmm**
 <img width="1017" height="578" alt="image" src="https://github.com/user-attachments/assets/939ddf57-e723-4b31-827a-3428adbb1cd6" /><br>
 

 <br><br><br>**1.Exchanges**
 <br>&emsp; reference and hedging exchange(A) : deep liquidity and fast price discovery.
 <br>&emsp; quoting exchange(B) : exchange with wider spreads or more favorable maker fees.
 <br><br><br>**2.how to trade?**
 <br>&emsp; 1. Determine the reference price based on the leading exchange.
 <br>&emsp; 2. Submit bid and ask limit orders on the quoting exchange around the reference price.
 <br>&emsp; 3. If a bid or ask order is filled on the (B), immediately submit an opposite-side IOC order on (A)
 <br><br><br>**3.HedgeExecutor**
 <br>&emsp; 1. IOC Hedge vs Post-Only Hedge
 <br>&emsp; 2. Multi-leg or Failover
 <br>&emsp; 3. Factor-Level Exposure Management and De-risking

 <br><br><br>**Pricing**
<br><br>**1.Reference Price**
<br>ref   = hedge mid (use_microprice: the touch microprice)
<br><br><img width="200" alt="image" src="https://github.com/user-attachments/assets/aa8e79df-ef1c-4ad2-a12a-73691d9b3190" /><br><img width="200" alt="image" src="https://github.com/user-attachments/assets/ee4b91c3-eeab-4eb5-9040-9eed642fd5c2" />
<br><br>**2.adjust for a persistent price difference**
<br><br>**2.1 EWMA Basis**
<br>basis = EWMA of (quote mid - ref), half-life basis_halflife_s; 0 turns it off
<br><br><img width="240"  alt="image" src="https://github.com/user-attachments/assets/a3c64a5f-6f2d-4d59-be09-5d235bd7ce17" />
<br><img width="200" alt="image" src="https://github.com/user-attachments/assets/1abc7cb2-7f73-44b6-8d8f-fb20a8955021" /><br>
<br>**2.2 Mark Basis**
<br>mark_basis: (quote mark - quote index) - (hedge mark - hedge index)<br>
<img width="250"  alt="image" src="https://github.com/user-attachments/assets/bff4cba3-e442-498a-a611-95e3ea48384f" /><br>
<br>>> I : The underlying asset’s reference price, calculated as a weighted average of prices across spot exchanges.
<br>>> M : The official valuation price of a derivative, used by futures exchanges 
<br>&emsp; to determine liquidation and calculate unrealized PnL.
<br><br><br>**3.Funding carry**
<br>carry = ref * (hedge funding - quote funding) over funding_horizon_s; 0 turns it off
<br>>> ref : refrence price x percentage 
<br>>> funding_horizon_s  : Estimate the average position holding time in seconds.
<br><br><img width="500" alt="image"  src="https://github.com/user-attachments/assets/fb833b9a-82c2-40ee-bcfc-c899a447efac" /><br>
<br><img width="400"  alt="image" src="https://github.com/user-attachments/assets/189d131d-333b-4cb3-820d-2daacd642d6d" />
<br><br><br>**4. Quote Venue's fair Value**
<br><br>fair  = ref + basis + carry

<br>>>1. Bid side: Since a fill generates a funding gain equal to carry, buying at a higher price by the same amount preserves the break-even point. → Shift the bid upward by carry.<br><br><br>

<br><br><br>**5. half spread, bid**
<br>half  = fair * (edge_bps + quote maker fee + hedge taker fee + slippage_bps)
<br>>> edge : margine.
<br>>> bid   = fair - half, rounded down; ask = fair + half, rounded up
<br><br><br>**6.size**

<br>size  = one level of quote_qty, base units

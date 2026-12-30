**[Set it up]**
<br><br>**1. Add a HedgeExecutor member to the strategy. In on_start, add the sources and the hedges, then call start**
<br>
```cpp
void on_start(auto& ctx) noexcept {
  const HedgedParams& p = params();
  HedgeExecutor::Config c;
  c.name = "hedged_mm";
  c.tag = 0x4844'4745;          // Tag for regular hedge orders
  c.derisk_tag = 0x4844'5253;   // Tag for de-risking orders
  c.stale = milliseconds(2000);   // Stale quote threshold for the hedge instrument : 2s
  c.derisk_after = p.derisk_after_ms; //Unhedged duration before triggering de-risking
  c.derisk_step = p.quote_qty;        //de-risk >> Max de-risking qty per attempt
  c.derisk_interval = milliseconds(500);    //De-risking attempt interval (0.5s)
  c.derisk_tolerance = p.hedge_tolerance_bps; // IOC slippage tolerance
  hedge_.reset();                  //Clears and resets the object's internal state
  static_cast<void>(hedge_.add_source(kQuote));  //kQuote : quote instrument 
  static_cast<void>(hedge_.add_hedge(InstrumentId{1}, p.hedge_tolerance_bps)); //1st hedging instrument
  static_cast<void>(hedge_.add_hedge(InstrumentId{2}, p.hedge_tolerance_bps));  // 2nd hedging instrument
  if (!hedge_.start(ctx, c)) return;
  static_cast<void>(ctx.every(milliseconds(100), kTimer)); //0.1s timer.
}
```

<br><br>**2. forward hook**
<br><br> 2-1.The strategy forwards hook received from the engine to the HedgeExecutor.
<br> 2-2. Each returns whether the event concerned the executor, so the strategy can requote only then
<br> 2-3. HedgeExecutor does not have its own timer.
<br>>>The strategy calls hedge_.on_timer() on every kTimer tick, triggering HedgeExecutor's internal time-based logic
<br>

```cpp
// The executor sees every hook it needs; the quotes follow what it can do.
void on_book(auto& ctx, InstrumentId id, const auto&) noexcept {  //ctx: The strategy accesses the engine's data.
  hedge_.on_book(ctx, id);  // Forwards the newly received quote update to HedgeExecutor.
  quote(ctx);    //Updates the strategy’s maker quotes (requotes). /quote is in strategy.
}
void on_fill(auto& ctx, const Fill& f) noexcept {
  if (hedge_.on_fill(ctx, f)) quote(ctx);           //Forward the fill event (f) to HedgeExecutor.
}
void on_order_update(auto& ctx, const OmsUpdate& u) noexcept {
  if (hedge_.on_order_update(ctx, u)) quote(ctx);    //if order state is changed, releated information is transfered
}                                                    //to hedge executor.
void on_timer(auto& ctx, TimerId, std::uint64_t) noexcept {
  hedge_.on_timer(ctx);                                            //on timer. 
  quote(ctx);
}
void on_connection(auto& ctx, const ConnectionStateMsg& m) noexcept {   //When a venue's connection state changes
  hedge_.on_connection(ctx, m);   
  quote(ctx);
}
void on_balance(auto& ctx, const BalanceMsg& m) noexcept {  // When the exchange account balance is updated
  if (hedge_.on_balance(ctx, m)) quote(ctx);
}
```
<br>**3.Quote from what the executor can do**
<br><br>**3-1. Pull the quotes while can_hedge(ctx) is false.**
<br>**3-2. when executor is on hold()** 
<br> &emsp;>> quote only the side that reduces the residual.<br>

```cpp
void quote(auto& ctx) noexcept {
  const auto& b = ctx.book(kQuote);     //read orderbook data of kquote (kquote : quote instrument.)
  if (!hedge_.ready() || !b.is_valid() || !hedge_.can_hedge(ctx)) {
    ctx.pull_quotes(kQuote);
    return;
  }
  const Instrument& inst = ctx.instrument(kQuote);
  const Price m = b.mid();                                  //Quote mid will catch up to fair.
  const Price half = m * params().half_spread_bps;          // bps : percentage.
  const Qty qty = inst.round_qty(params().quote_qty);      
  const Qty open = hedge_.residual(ctx);                 //unhedged_residual.
  DesiredQuotes q;          //the target quote state the strategy wants resting on the exchange.
  if (!(hedge_.held() && open.is_positive())) q.bid(inst.round_price(m - half, Side::Buy), qty);
  if (!(hedge_.held() && open.is_negative())) q.ask(inst.round_price(m + half, Side::Sell), qty);  // set the bid/ask in q
  keep_passive(q, b.best_bid().price, b.best_ask().price, inst.tick);   //q.bid >= best_ask , q.ask <= best_bid (inst.tick)
  ctx.set_quotes(kQuote, q);    //set order to quote instrument
}
```
<br><br>**3-3 Cautions** 
<br>&emsp; 1. Can_hedge : false
<br>&emsp;&emsp;>> no hedge instrument can take a hedge that adds to its position
<br>&emsp;&emsp;>> hedging is halted.
<br>&emsp; 2. set_target(qty)
<br>&emsp;&emsp;>> unhedged = net position(quoting position + hedging position) - target. : we set the target.
<br>&emsp; 3. Modifiable and Fixed Parameters after on_start
<br>&emsp;&emsp;>> Modifiable : set_config and set_tolerance / Fixed : legs

<br><br><br><br>**4.What it sends**
<br><br>**1. Residual**
```cpp
residual = sum of source positions + sum of hedge positions - target     (base units: qty * contract_multiplier)
```
<br><img width="600"  alt="image" src="https://github.com/user-attachments/assets/d31d52b6-53bd-4603-af4f-379e6825fe01" />
<br><br>**2. Hedge**
<br>&emsp; 1. IOC limit on the first usable hedge instrument.
<br>&emsp; 2. -Residual(base unit : 1BTC) in its contracts : make residual zero.
<br>&emsp; <img width="400"  alt="image" src="https://github.com/user-attachments/assets/1a71e8a1-d386-413b-89fc-5296174b3b38" />
<br>&emsp; 3. Rounded down to the lot.
<br>&emsp;&emsp;>> Hedge orders: round down..
<br>&emsp; 4. capped at max_qty.
<br>&emsp; 5. priced its tolerance through the touch
<br>&emsp; 6. then cut to what [risk] admits for one order.
<br>&emsp;&emsp;>> it is connected with Can_hedge ( de-risk , fallback )
<br><br>**Sizing comes from positions(not from fill counts / restart)**
<br>**order is in flight at a time : waiting for its terminal confirmation**
<br><br><br>**3. 8 edge-case handling rules : situation , what executor does.**
<br><br>1. order quantity <= risk headroom : cut orders
<br><img width="600"  alt="image" src="https://github.com/user-attachments/assets/f4cc73b8-c8c4-4d73-8008-fa8bbf291e68" />
<br><br>2. if cut orders are lower than min. (headroom < min)
<br><img width="600"  alt="image" src="https://github.com/user-attachments/assets/e91993af-c08e-4bcc-a5da-b6aef6c7cb42" />
<br>>>sends the order whole; the engine refuses it, which counts as a failure of the instrument
<br><br>3. residual under the lot, min_qty or min_notional.
<br><img width="600" alt="image" src="https://github.com/user-attachments/assets/0ae6411f-d7e9-49ec-b0ac-a1c6edd906d9" />
<br>>>even if we can transfer Backup Hedge Venue residual, we don't send order.
<br><br>4. residual under the lot or min_qty of every hedge instrument
<br><img width="600" alt="image" src="https://github.com/user-attachments/assets/f4acbf31-e3d6-488a-8960-7b037a8cb905" />
<br>>> Even if all hedge venue died, we don't send order.
<br><br>5. a venue is reconciling : 
<br><img width="600"  alt="image" src="https://github.com/user-attachments/assets/a4b91fd9-c656-49b4-aee7-cd5257e738c3" />
<br>>> passes by itself. : use Backup Hedge Venue 
<br><br>6. Counts a failure 
<br><img width="600"  alt="image" src="https://github.com/user-attachments/assets/e889cf7c-2809-4b87-93f8-d67c1763cd4d" />
<br><br>7. Without the venue saying how
<br><img width="600"  alt="image" src="https://github.com/user-attachments/assets/2670c56d-e4bb-4afd-891f-0258d03e1ca3" />
<br>>>uncertain_hold : ack-timeout cancel / reconciliation drop with quantity unaccounted for / generic VenueReject

<br><br><br><br>**5. Hedge a factor.
<br>1. hedge order quantity.
<br><img width="400" alt="image" src="https://github.com/user-attachments/assets/64c1f983-a9de-4bdd-8900-735c3b17cfb5" />
<br>>>loading : The sensitivity of one hedge contract's value to a move in one unit contract's value.
```cpp
hedge_.set_factor(ctx.factor("SOXL"));   // [factors.SOXL] unit = "binance_usdm:SOXLUSDT"
hedge_.add_hedge(soxl, Ratio::from_bps(5));  //hedge limit bps.
hedge_.start(ctx, cfg);
```
<br>

??A fill on any instrument that loads the factor wakes the executor, as a source fill does. A beta book of single stocks hedged with an index future, or an option book's delta with the perpetual, is the same setup with different loadings.???


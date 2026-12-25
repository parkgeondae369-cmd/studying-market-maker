# studying---fastMM

1. paper - src > live > session > warm standby
   -Related Theory : hierarchy [A Tour of C++ Study Notes](https://github.com/parkgeondae369-cmd/Studying---A-tour-of-C-)

```cpp
std::unique_ptr<venues::Venue> venue;
PaperVenue* paper = nullptr;
slot->paper = p.get()
s->paper->quotes() or...          

```


<details>
<summary><code>class PaperVenue final : public venues::Venue</code></summary>

```cpp
class PaperVenue final : public venues::Venue {
 public:
  PaperVenue(std::unique_ptr<venues::Venue> inner, bool replace);    //Constructor declaration

  [[nodiscard]] VenueId id() const noexcept override { return inner_->id(); }                    //inner > base class subobject. > vtbl > id()    , venue id 
  [[nodiscard]] std::string_view name() const noexcept override { return inner_->name(); }       // id's name : "binance"
  [[nodiscard]] venues::VenueCaps caps() const noexcept override;                                //the underlying connector’s capabilities  

  Result<void, std::string> load_reference_data(InstrumentTable& instruments) override {         // Load instrument information and trading rules.
    return inner_->load_reference_data(instruments);
  }

  bool refresh_rules() override { return inner_->refresh_rules(); }                              // Reload and update the trading rules for registered instruments.

  Result<std::vector<venues::VenueFee>, std::string> account_fees(                               // Query the trading fee rates that apply to the account for the specified instruments.
      const InstrumentTable& instruments) override {
    return inner_->account_fees(instruments);
  }

  [[nodiscard]] bool refused_account_settings() const noexcept override {                        //// Check whether the underlying connector reports rejected account settings.
    return inner_->refused_account_settings();
  }

  void attach(const venues::SymbolTable& symbols,
              const InstrumentTable& instruments,
              venues::EventSink& md_sink,
              venues::EventSink& order_sink,
              MsgRing* outbound) override;

  void connect(net::Reactor& reactor) override { inner_->connect(reactor); }
  void disconnect() override { inner_->disconnect(); }

  void subscribe(std::span<const InstrumentId> instruments) override {
    inner_->subscribe(instruments);
  }

  void on_timer(std::int64_t now_ns) override { inner_->on_timer(now_ns); }
  void on_wake() override;
  void send_now(std::span<const EventHeader* const> batch) override;
  void poll() noexcept override { inner_->poll(); }
  void resync_books() override { inner_->resync_books(); }
  void request_open_orders() override;
  bool cancel_all() override;
  [[nodiscard]] venues::VenueStatus status() const noexcept override { return inner_->status(); }

  std::unique_ptr<venues::MdCopy> make_md_copy(venues::EventSink& sink,
                                              venues::UpdateFilter& filter) override {
    return inner_->make_md_copy(sink, filter);
  }

  [[nodiscard]] std::uint32_t md_copies_requested() const noexcept override {
    return inner_->md_copies_requested();
  }

  [[nodiscard]] std::vector<PaperQuotes> quotes() const;
  [[nodiscard]] PaperTotals totals() const;

 private:
  struct Order {
    InstrumentId instrument;
    Side side;
    Price price;
    Qty qty;
  };

  struct Counts {
    std::uint64_t news = 0;
    std::uint64_t cancels = 0;
    std::uint64_t replaces = 0;
  };

  void handle(const EventHeader& h);
  void ack(InstrumentId inst, ClientOrderId id, std::uint64_t venue_id);
  void expire(InstrumentId inst, ClientOrderId id, std::uint64_t venue_id);
  void reconcile_snapshot();

  std::unique_ptr<venues::Venue> inner_;
  bool replace_;
  const InstrumentTable* instruments_ = nullptr;
  venues::EventSink* order_sink_ = nullptr;
  MsgRing* outbound_ = nullptr;
  MsgRing inner_outbound_{1U << 12};
  mutable std::mutex mu_;
  std::unordered_map<std::uint64_t, Order> orders_;
  std::unordered_map<std::uint32_t, Counts> counts_;
  std::uint64_t next_venue_id_ = 0;
};
```

</details>

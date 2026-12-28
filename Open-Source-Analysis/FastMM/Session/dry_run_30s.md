--------------------------------------------------------------------------------
FIXED CONFIGURATION (`config.toml`)
--------------------------------------------------------------------------------
- Strategy            : basic_mm
- Spread              : +/- 15 bps from mid-price
- Order Quantity      : 0.0003 BTC
- Requote Threshold   : 100 ticks ($1.00)
- Min Requote Interval: 1,000 ms
- Mode                : dry_run

All timestamps below are in UTC (`03:27:xx.xxx`).
<br>Thread IDs:
 <br> [5599] Session (Main)
 <br> [5604] Binance Network
  <br>[5605] Engine


<br> **[How config.toml to be used]**
<br><img width="1344" height="756" alt="image" src="/images/617c4e86-4b40-404a-b27f-f3b4817a315b.png" /><br>
<img width="1344" height="756" alt="image" src="https://github.com/user-attachments/assets/b7d55a74-8e5c-4d58-800e-5e5c68ba4887" />

<br>**1. file path** <br>
CLI::App app <br>app.add_option("--config", opts.config_path, "engine / venue / strategy configuration (required)")
      ->option_text("<file>");
<br> >> The file path provided after --config is stored in opts.config_path
<br><br> **2. stored to cfg**<br>

Config::LoadOptions lo; //api key
<br> cfg = Config::load(opts.config_path, lo)  >> parse() >> doc : stored to cfg.

<br> **2.1 strategy** 
```cpp
class StrategyRegistry { 
~~~ 
nodiscard const StrategyEntry* find(std::stringview name) const noexcept {
 for (const StrategyEntry& e : entries) {
 if (e.name == name) return &e;
 }
 return nullptr;
~~~
private:
    std::vector<StrategyEntry> entries_;
};

const StrategyEntry* const strategy =
      custom != nullptr ? nullptr : StrategyRegistry::instance().find(cfg.strategy.name);
  if (custom != nullptr && !custom->make) {
    std::fprintf(
        stderr, "%s: the strategy '%s' has no runner factory\n", prog, custom->name.c_str());
    return kExitConfig;
  }
  

 ```
<br><br> **2.2 params**
<br>
```cpp 
struct RunnerDeps {
ParamMap params;
~}

deps.params = cfg.strategy.params;

```
<br> **3.strategy registry**
<br>>>before control loop start.
<br>
```cpp 

struct StrategyEntry {
  using Factory = std::unique_ptr<IEngineRunner> (*)(TransportKind, RunnerDeps&);
  std::array<Factory, kTransportKinds> factories{}; 
  }

  
[[nodiscard]] std::unique_ptr<IEngineRunner> make(std::string_view name,
                                                    TransportKind kind,
                                                    RunnerDeps& deps) const {
    const StrategyEntry* e = find(name);
    if (e == nullptr || !e->supports(kind)) return nullptr;
    return e->factories[static_cast<std::size_t>(kind)](kind, deps);
  }

  
try {
    runner = custom != nullptr
                 ? custom->make(deps)
                 : StrategyRegistry::instance().make(strategy->name, TransportKind::Live, deps);
  } catch (const std::exception& e) {
    std::fprintf(stderr, "%s: %s\n", prog, e.what());
    return kExitConfig;
  }
```

<br>**3.1 factories**


```cpp
class StrategyRegistry {
AddResult try_add(~){
e.factories[k] = factory;   
}}


template <class S, Transports Enabled = Transports::All>
void register_strategy(StrategyRegistry& r) {
 if constexpr (has(Enabled, Transports::Live)) add(TransportKind::Live, &live_factory<S>);
} //S : basicMM , add calls try_add of class StrategyRegistry.
```
<br>result : e.factories[1] = &live_factory<BasicMM>; // live = 1

**4. live factory , make_live_runner , make_engine_runner**
<br> runner = live_factory<BasicMM>(kind, deps)<br>

```cpp
template <class S>
std::unique_ptr<IEngineRunner> live_factory(
    TransportKind kind, RunnerDeps& deps
) {
    static_assert(StrategyLike<S>,
                  "fastmm: live_factory<S> needs a strategy: static name(), static schema() and a "
                  "default constructor");

    return live::make_live_runner<S>(kind, deps);
}
----------------------------
struct LiveBackend {
    TscClock* clock = nullptr;
    LiveTransport* transport = nullptr;
    RingFeed* feed = nullptr;
};

-------------------------------
template <StrategyLike S>
std::unique_ptr<IEngineRunner> make_live_runner(
    TransportKind kind, RunnerDeps& deps
) {
    if (kind != TransportKind::Live || deps.backend == nullptr)
        return nullptr;

    auto* b = static_cast<LiveBackend*>(deps.backend);  //pointer of LiveBackend

    return make_engine_runner<S>(
        deps, *b->clock, *b->transport, *b->feed
    );
}

------------------------
std::unique_ptr<IEngineRunner> make_engine_runner(
    RunnerDeps& deps,
    Clock& clock,
    Transport& transport,
    Feed& feed
) {
    using E = Engine<S, Clock, Transport, Feed>;

    auto strategy = std::make_unique<S>();

    if (auto err = strategy->configure(deps.params))
        throw std::invalid_argument(std::string(S::name()) + ": " + *err);

    if constexpr (requires(const S& s) {
        s.check_instruments(*deps.instruments);
    }) {
        if (auto err = strategy->check_instruments(*deps.instruments))
            throw std::invalid_argument(std::string(S::name()) + ": " + *err);
    }

    auto engine = std::make_unique<E>(
        deps.engine,
        *deps.instruments,
        clock,
        transport,
        feed,
        *strategy,
        deps.journal_ring,
        deps.record_ring
    );

    return std::make_unique<EngineRunner<E, S>>(
        std::move(strategy), std::move(engine)
    );
}
```
**6.Initiate basic mm** 
```cpp

  engine_thread = std::thread([&] { runner->run(); });
  
 ```
 
**7. configure** 
<br> 1.change default values of BasicMMParams to config.toml<br>

```cpp
std::optional<std::string> configure(const ParamMap& m) {
    Params next = params_;

    if (auto err = next.apply(m)) return err;

    if (auto err = detail::validate_params(next)) return err;

    params_ = next;

    if constexpr (Scope == ParamScope::PerInstrument) {
        per_instrument_.fill(params_);
        for (ParamMask& own : own_) own.reset();
    }

    return std::nullopt;
}
```

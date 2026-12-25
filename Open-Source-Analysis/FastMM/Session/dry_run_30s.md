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


<br> **1.How config.toml to be used**<br>
<img width="1344" height="756" alt="image" src="https://github.com/user-attachments/assets/617c4e86-4b40-404a-b27f-f3b4817a315b" /><br>

<br>1. file path <br>
CLI::App app <br>app.add_option("--config", opts.config_path, "engine / venue / strategy configuration (required)")
      ->option_text("<file>");
<br> >> The file path provided after --config is stored in opts.config_path
<br><br> 2. stored to cfg<br>
Config::LoadOptions lo; //api key
<br> cfg = Config::load(opts.config_path, lo)  >> parse() >> doc : stored to cfg.





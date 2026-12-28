MODE: EXECUTE - orders were sent to the Alpaca PAPER account
report: full (scheduled=True)
performance: since last run (2026-12-21) +0.00% vs SPY +0.97% | since start (2026-10-19) -0.48% vs SPY -4.14%
position AMZN   qty=18 avg=274.06 pl=-0.09 (-0.00%) stop=259.62
position META   qty=6 avg=729.12 pl=-1.35 (-0.03%) stop=682.47
run today=2026-12-28 as_of=2026-12-27 market_open=True signal_window=5 sessions
equity=99,515.90 cash=99,515.90 positions=- new_positions_this_week=0
breakers: halt=False block_new=False prev_week=+0.00% drawdown=0.48%
signals=2: buy AMZN, buy META
approved buy  AMZN   qty=18 ref=274.02 stop=259.62 (position_cap) | MA20 crossed above MA50 2 session(s) ago
approved buy  META   qty=6 ref=728.88 stop=682.47 (position_cap) | MA20 crossed above MA50 3 session(s) ago
exec filled    buy  AMZN   qty=18 stop=259.62 id=tb-2026-12-28-AMZN-buy 
exec filled    buy  META   qty=6 stop=682.47 id=tb-2026-12-28-META-buy 
orders_sent=2
execution quality: 2 new fill(s); market fills all-time +2.3 bps over 4 (backtest assumes 5 bps); stop fills 2
shadow check: OK (live == backtest path: buy AMZN, buy META)
next: write reports/weekly/2026-12-28.md from prompts/templates/report_full.md; sentiment -> runs/2026-12-28/sentiment.json then `record-sentiment`

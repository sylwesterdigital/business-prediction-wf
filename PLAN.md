# MVP plan: AI demand forecasting + daily bake/proofing planner (Flask + Jinja + Python)

## 0) Scope (MVP)

* Inputs: historical sales (CSV upload or POS API), store/product master, external signals (weather, holidays, local events, typical paydays).
* Output: per-store, per-day schedule like “Proof 200 croissants at 06:00, bake 120 at 08:00, hold 80 for 11:00”.
* Surfaces: daily email + lightweight Flask/Jinja dashboard.
* Cadence: batch job once per day (e.g., 03:00 local) for tomorrow; re-run on demand.
* Later (not MVP): real-time updates, deeper POS integrations, waste feedback loop, staff constraints, truck routing.

---

## 1) Architecture (simple + pragmatic)

**Tech stack**

* Backend: Python 3.11, Flask, SQLAlchemy, Celery (optional later), cron/APScheduler (MVP).
* Data: Postgres (prod) or SQLite (dev). Pandas for ETL.
* Forecasting: statsmodels (SARIMAX) or Prophet for baseline; XGBoost/LightGBM optional if time allows.
* Features: pandas, holidays library, simple event CSV, weather from a free API (cached).
* Auth: Flask-Login (single tenant for MVP).
* Emails/Slack: SMTP (e.g., SendGrid) + Slack incoming webhook.
* Deploy: single VM/container on Fly.io/Render/Heroku; daily job via cron.

**High-level flow**

1. Ingest → 2. Feature build → 3. Train/Update models → 4. Forecast next day by store/SKU →
2. Translate demand → bake/proof schedule with simple rules → 6. Persist → 7. Email/Slack + dashboard.

---

## 2) Data model (minimal tables)

**stores**

* id (pk), name, timezone, address, lat, lon

**products**

* id (pk), name, category, proof\_time\_min, bake\_time\_min, batch\_size, shelf\_life\_hours, default\_dayparts (e.g., `[08:00, 11:00, 14:00]`)

**sales**

* id, store\_id, product\_id, ts (datetime), qty (int), price (optional), source (“csv”|“pos”)

**cal\_events** (holidays/paydays/local events)

* id, market (city/region), start\_ts, end\_ts, weight (float), name, type (“holiday”|“event”|“payday”)

**weather\_daily**

* id, store\_id, date, temp\_c, precip\_mm, is\_rain, is\_hot, is\_cold

**forecasts**

* id, run\_date, target\_date, store\_id, product\_id, demand\_qty, model\_name, features\_json, mae\_7d (optional)

**plans**

* id, target\_date, store\_id, product\_id, step (“proof”|“bake”|“hold”), qty, at\_time

**users** (basic auth)

* id, email, password\_hash, role

---

## 3) Data ingestion

**CSV**

* Upload via `/ingest/csv` (Jinja form). Expected columns: `date, time, store_code, product_sku, qty`.
* Map to IDs via `stores` and `products` lookup; store raw CSV for traceability.

**POS API (optional MVP)**

* Pluggable connector pattern: implement `fetch_sales(start, end)` with secrets in `.env`.
* Run nightly.

**Weather**

* For MVP, pull yesterday→+7 days daily forecast for each store lat/lon; cache in `weather_daily`.

**Holidays & paydays**

* `python-holidays` for national holidays; a simple CSV for paydays (“1st and 15th”, “last working day”).
* Local events: CSV upload or Google Sheet import.

---

## 4) Feature engineering (day-level)

For each `(store, product, date)`:

* Lags: `qty_d-1, d-7, d-14, d-28`, moving averages (7/14/28).
* Calendar: dow, is\_weekend, month, week\_of\_year.
* Holiday/event/payday indicators (and distance-to-event).
* Weather: temp bins, rain flag, precip\_mm.
* Price/promotions if available.
* Closed days (if zero sales historically on a weekday, flag).

---

## 5) Forecasting approach (keep it simple)

**Baseline (fastest)**

* Seasonal naïve / moving average with dow seasonality:
  `forecast = avg(qty on same DOW last 4–8 weeks) * multipliers(holiday/event/weather)`
* Good for initial accuracy and speed.

**Upgradeable**

* Per (store, product) SARIMAX with exogenous features (weather, holiday flags).
  Fall back to baseline if short history (<8 weeks) or unstable fit.

**Model cadence**

* Retrain weekly; refit nightly with latest data. Save per-series metrics (MAE, MAPE).

---

## 6) Plan generation from demand

Goal: convert demand into actionable steps across dayparts.

**Inputs:** demand\_qty for the day, product rules (proof/bake times, batch\_size, shelf life), standard dayparts.
**Algorithm (MVP):**

1. Split demand into dayparts using learned split ratios per product/store (e.g., 60% morning, 30% late morning, 10% afternoon). Default from `products.default_dayparts`.
2. Round each slot to nearest `batch_size` (avoid partial trays).
3. Ensure freshness: don’t bake earlier than `shelf_life_hours` before expected consumption.
4. Back-schedule proof times: `proof_at = bake_at - proof_time_min`.
5. Create steps:

   * `Proof X at HH:MM`
   * `Bake Y at HH:MM`
   * `Hold Z for HH:MM` (par-baked or thaw if using congelation).
6. Apply guardrails:

   * Minimum display qty per slot (e.g., keep 20 croissants at opening).
   * Max oven capacity per slot (optional MVP).
   * Waste cap: do not exceed `avg_waste + buffer`.

**Example rule set (croissant)**

* batch\_size=20, proof=120 min, bake=18 min, shelf\_life=6h, dayparts=\[06:00, 08:00, 11:00].

---

## 7) Flask app skeleton

**Routes**

* `GET /` dashboard summary (today/tomorrow plans, exceptions).
* `GET /plans?date=YYYY-MM-DD` list by store.
* `GET /store/<id>/plan?date=...` detail.
* `POST /ingest/csv` upload sales/events.
* `POST /run` trigger forecast now (admin).
* `GET /products` and `/stores` CRUD forms (MVP: CSV import).

**Minimal app structure**

```
/app
  /blueprints
    dashboard.py
    ingest.py
    forecast.py
    plans.py
  /services
    etl.py
    features.py
    model.py
    plan_builder.py
    notifier.py
    weather.py
    holidays.py
  /templates
    base.html
    dashboard.html
    plan_detail.html
    email_plan.html
  /models.py
  /config.py
  app.py
```

**Example: `plan_builder.py` (pseudo)**

```python
def build_plan_for_store_date(store_id, target_date, forecasts, products, rules):
    plans = []
    for f in forecasts:  # each is a product forecast
        prod = products[f.product_id]
        dayparts = prod.default_dayparts  # ["06:00","08:00","11:00"]
        split = learn_or_default_split(store_id, prod.id)  # e.g., [0.5,0.3,0.2]
        slot_qty = round_to_batch([f.demand_qty * s for s in split], prod.batch_size)

        for slot, qty in zip(dayparts, slot_qty):
            bake_at = dt.combine(target_date, parse_time(slot))
            proof_at = bake_at - timedelta(minutes=prod.proof_time_min)
            if qty > 0:
                plans.append(step(store_id, prod.id, target_date, "proof", qty, proof_at))
                plans.append(step(store_id, prod.id, target_date, "bake",  qty, bake_at))
                # Optional "hold" if policy requires
    return plans
```

**Email render (`email_plan.html`, Jinja)**

```html
<h2>{{ store.name }} — Plan for {{ target_date }}</h2>
<ul>
{% for p in plans %}
  <li>{{ p.at_time.strftime("%H:%M") }} — {{ p.step|capitalize }} {{ p.qty }} {{ p.product_name }}</li>
{% endfor %}
</ul>
```

**Flask email send (SMTP)**

```python
def send_daily_email(store_id, date):
    ctx = build_context(store_id, date)  # fetch plans + store
    html = render_template("email_plan.html", **ctx)
    msg = MIMEMultipart("alternative")
    msg["Subject"] = f"{ctx['store'].name} plan for {date}"
    msg["To"] = ctx["store"].manager_email
    msg.attach(MIMEText(html, "html"))
    smtp_send(msg)
```

---

## 8) Dashboard (Jinja + minimal CSS)

* Today/Tomorrow toggle.
* Store selector.
* Table: Time | Step | Qty | Product | Notes.
* Badges for exceptions: low history, high uncertainty, “exceeds oven capacity”, “weather anomaly”.
* Button: “Re-run forecast” (admin).

---

## 9) Scheduling

* Use APScheduler or system cron on the server.
* Jobs:

  * 01:30 fetch POS + CSV merges
  * 01:40 update features (weather/holidays/events)
  * 01:50 train/refit lightweight models (or weekly)
  * 02:10 generate forecasts
  * 02:20 build plans
  * 02:30 email + Slack

Example crontab:

```
30 1 * * * /venv/bin/python manage.py run_job ingest
40 1 * * * /venv/bin/python manage.py run_job features
10 2 * * * /venv/bin/python manage.py run_job forecast
20 2 * * * /venv/bin/python manage.py run_job plan
30 2 * * * /venv/bin/python manage.py run_job notify
```

---

## 10) CSV templates (for quick start)

**sales.csv**

```
date,time,store_code,product_sku,qty
2025-08-01,08:05,LDN-1,CRS,18
...
```

**products.csv**

```
product_sku,name,category,proof_time_min,bake_time_min,batch_size,shelf_life_hours,default_dayparts
CRS,Croissant,viennoiserie,120,18,20,6,"06:00|08:00|11:00"
```

**stores.csv**

```
store_code,name,timezone,lat,lon,manager_email
LDN-1,Shoreditch,Europe/London,51.52,-0.07,shoreditch@chain.com
```

**events.csv**

```
market,start_ts,end_ts,weight,name,type
London,2025-10-05T00:00,2025-10-05T23:59,1.3,Marathon,event
```

---

## 11) Quality & metrics (MVP)

* Backtest last 8–12 weeks; report MAPE/MAE per (store, product).
* Calibration card on dashboard (“% within ±10/20/30%”).
* Simple alert: if forecast >> recent max by >2σ, flag for human review.

---

## 12) Security & ops

* .env for API keys and SMTP secrets.
* Basic auth; rate-limit admin actions.
* Structured logs; store job run logs in DB table `job_runs`.
* Daily DB backup to object storage.

---

## 13) Build plan & roles (2–3 weeks MVP)

**Week 1**

* Project scaffold, DB models/migrations, CSV uploads, basic dashboard.
* Feature builders (calendar, weather, events).
* Baseline forecast (seasonal naïve + multipliers).
* Plan builder rules.

**Week 2**

* Email/Slack outputs, job scheduling, POS connector stub.
* Backtests + accuracy metrics view.
* UX polish (plan page, exception badges).
* Pilot with 1–2 stores, 5–10 SKUs.

**Stretch**

* SARIMAX with exogenous features on top 10 SKUs.
* Oven-capacity constraint toggle.
* Per-store daypart learning.

---

## 14) Risks & mitigations

* **Sparse history:** fall back to analog stores/products; more conservative plans.
* **Weather noise:** cap weather multipliers; use categorical bins.
* **Holiday shifts:** manual overrides on plan page.
* **Batch rounding waste:** set rounding-down with safety stock minute bake (small top-up batch at 10:30).

---

## 15) Minimal code snippets to start

**Flask app bootstrap (`app.py`)**

```python
from flask import Flask
from models import db, migrate
from blueprints.dashboard import bp as dashboard_bp
from blueprints.ingest import bp as ingest_bp

def create_app():
    app = Flask(__name__)
    app.config.from_object("config.Config")
    db.init_app(app); migrate.init_app(app, db)
    app.register_blueprint(dashboard_bp)
    app.register_blueprint(ingest_bp, url_prefix="/ingest")
    return app

app = create_app()
```

**Baseline forecast (per series)**

```python
def seasonal_naive_dow(series):
    # series: pandas Series indexed by date with daily totals
    dow = series.groupby(series.index.dayofweek).tail(8).groupby(series.index.dayofweek).mean()
    # if missing, fallback to overall mean
    res = {d: dow.get(d, series.mean()) for d in range(7)}
    return res  # map dow->qty
```

**Holiday/weather multiplier (very simple)**

```python
def demand_multiplier(date, is_holiday, event_weight, temp_c, is_rain):
    m = 1.0
    if is_holiday: m *= 1.15
    if event_weight: m *= event_weight
    if temp_c >= 24: m *= 0.95  # fewer hot bakes
    if is_rain: m *= 1.05      # comfort uptick
    return m
```

---

## 16) What the end user receives (MVP)

**Email example**

* Subject: “Shoreditch — Plan for 2025-10-03”
* Body:

  * 06:00 — Proof 200 croissants
  * 08:00 — Bake 120 croissants
  * 11:00 — Bake 80 croissants
  * 07:30 — Bake 30 pain au chocolat
  * Notes: rain expected; added +5% morning batch.

**Dashboard**

* Dropdown: date, store.
* Table with steps + export CSV; “Send email again” button.

---

## 17) Next steps after MVP

* Real-time updates (POS intraday, sell-through feedback).
* Staff/oven capacity constraints via simple MILP or greedy packing.
* Automatic top-up suggestions based on live sell-through.
* Multi-tenant auth, audit logs, API for franchisees.
* Mobile-friendly interface and QR printouts per rack.


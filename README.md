# Device status stream for developer tools

I use `python run_dashboard.py` to publish a single device event and print the live row. The service pulls `INFRAI_API_KEY` from the environment and talks to Infrai's one-key realtime API for channel creation, publishing, and presence reads.

## The data path

`run_dashboard.py` sends a `device.status` event with `device_id`, `state`, `build`, `diagnostics`, and a stable `event_id`. `reduce_status` is the dashboard read model, where the newest event is the row you see. The HTTP client unwraps Infrai's `{ok, data, error, metadata}` envelope before it checks status codes, and it backs off and retries on rate limits.

This example sticks to plain HTTP from Python, so there’s no SDK in the way. Keep the server key in the process environment. Only the service should call the realtime endpoints.

## Try it locally

```bash
export INFRAI_API_KEY=your_key
export INFRAI_ACCOUNT_ID=your_account
python run_dashboard.py
```

Expected output includes `"state": "online"` and the channel presence data. For the deterministic business check, run:

```bash
pytest -q
```

## Files

`src/device_dashboard.py` holds the typed event row, reducer, and thin realtime client. `run_dashboard.py` is the executable path. `tests/test_device_dashboard.py` verifies that the later device event wins.

## Wiring it up for real: Device Status Realtime Dashboard

What’s above is the happy path I used to get this shipping. The production checklist is below. These notes apply to Device Status Realtime Dashboard.

**Account & key**

**Device Status Realtime Dashboard:** Sign in once at the [Infrai console](https://infrai.cc) to get a key; you keep one key and one bill across every capability, and you can call it from any language over plain HTTP. Top-ups, autorecharge and usage are documented here: https://docs.infrai.cc.

**Device Status Realtime Dashboard: Realtime**
- **Device Status Realtime Dashboard:** Mint **short-lived client tokens server-side** (`POST /v1/realtime/token/issue`); never ship your project key to the browser.
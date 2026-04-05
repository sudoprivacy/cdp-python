# cdp-python

Python types for Chrome DevTools Protocol — auto-generated from [Google's official CDP spec](https://github.com/niccokunzmann/chromium-cdp-python/main/spec).

## Usage

```python
from cdp import page, dom, input_, runtime

# CDP functions return generators (yield request, receive response)
nav = page.navigate(url="https://example.com")
request = next(nav)  # {"method": "Page.navigate", "params": {"url": "..."}}
# Send request via WebSocket, feed response back:
# nav.send(response)  → raises StopIteration with parsed result
```

## Regenerate from latest spec

```bash
pip install inflection
python generate.py
```

Downloads `browser_protocol.json` and `js_protocol.json` from Google's ChromeDevTools repository and generates Python modules in `cdp/`.

## Generator origin

The code generator is adapted from [nodriver](https://github.com/ultrafunkamsterdam/nodriver)'s `generate_cdp.py` (AGPL-3.0). It was extracted into a standalone repo so that:

1. CDP types can be updated independently from any browser automation framework
2. Multiple projects can share the same CDP types
3. Updates are as simple as `python generate.py` — no dependency on nodriver releases

## License

AGPL-3.0 (inherited from the generator's origin in nodriver)

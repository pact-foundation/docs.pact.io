---
title: Test expired previews with provider states
description: Use Pact Python to verify different responses for the same preview resource without waiting for expiry.
---

A media preview can expire while its identifier stays the same. In this example the UI offers playback for a usable preview and asks for a refresh after expiry. The application contract is HTTP `200` with a preview ID while it is usable, and HTTP `410` with the machine-readable code `preview_expired` when it expires.

| Provider state | Request | Expected response | UI action |
| --- | --- | --- | --- |
| The preview is usable | `GET /previews/clip-101` | `200` with `preview_id` | Play |
| The preview has expired | `GET /previews/clip-101` | `410` with `preview_expired` | Refresh |

The contract is between the UI and a media adapter your team owns. The adapter may integrate an external provider. I maintain EasyDown, and its [API documentation](https://easydown.org/docs/en/api) is a reference for integrations that receive authorised public media URLs. This fixture uses fixed JSON and verifies the adapter's responses locally.

## Generate both consumer interactions

Run each interaction in its own Pact mock server. Both interactions use the same method and path, and the provider state is set by the verifier on the provider side. Keeping the mock runs separate gives each consumer test an unambiguous response. Use distinct interaction descriptions and write the contracts to the same scratch directory with `overwrite=False` to retain both interactions.

## Inject expiry in the provider verifier

Map each state name to a callback which sets the expected fixture. The test HTTP server runs in a thread in the verifier process, so each callback updates the same server instance that handles the next request. The callbacks also set all state needed by the next interaction, making the verification independent of test order.

Save the following as `preview_pact.py`.

```python
"""Consumer and provider contract checks for a synthetic preview adapter."""

from http.client import HTTPConnection
from http.server import BaseHTTPRequestHandler, ThreadingHTTPServer
import json
from pathlib import Path
import sys
from tempfile import TemporaryDirectory
from threading import Thread

from pact import Pact, Verifier


PREVIEW_PATH = "/previews/clip-101"
READY = (200, {"preview_id": "clip-101"})
EXPIRED = (410, {"code": "preview_expired"})
PROVIDER = "preview-adapter"
CONSUMER = "preview-ui"


def preview_action(port):
    connection = HTTPConnection("127.0.0.1", port, timeout=3)
    try:
        connection.request("GET", PREVIEW_PATH)
        response = connection.getresponse()
        payload = json.loads(response.read())
        if response.status == 200:
            return "play", payload["preview_id"]
        if response.status == 410 and payload.get("code") == "preview_expired":
            return "refresh", None
        raise ValueError(f"Unexpected preview response {response.status}")
    finally:
        connection.close()


def write_contract(folder, description, state, expected_http, expected_action):
    pact = Pact(CONSUMER, PROVIDER).with_specification("V4")
    status, body = expected_http
    (
        pact.upon_receiving(description)
        .given(state)
        .with_request("GET", PREVIEW_PATH)
        .will_respond_with(status)
        .with_body(body, content_type="application/json")
    )
    with pact.serve(addr="127.0.0.1") as mock:
        assert preview_action(mock.port) == expected_action
    pact.write_file(folder, overwrite=False)


class PreviewHandler(BaseHTTPRequestHandler):
    def do_GET(self):
        if self.path != PREVIEW_PATH:
            self.send_error(404)
            return

        status, payload = self.server.preview_response
        body = json.dumps(payload).encode()
        self.send_response(status)
        self.send_header("Content-Type", "application/json")
        self.send_header("Content-Length", str(len(body)))
        self.end_headers()
        self.wfile.write(body)

    def log_message(self, format, *args):
        pass


def verify_provider(folder, simulate_regression):
    with ThreadingHTTPServer(("127.0.0.1", 0), PreviewHandler) as server:
        server.preview_response = (500, {"code": "state_not_configured"})

        def prepare_valid():
            server.preview_response = READY

        def prepare_expired():
            server.preview_response = READY if simulate_regression else EXPIRED

        thread = Thread(target=server.serve_forever, kwargs={"poll_interval": 0.05})
        thread.start()
        try:
            (
                Verifier(PROVIDER, host="127.0.0.1")
                .add_transport(url=f"http://127.0.0.1:{server.server_port}")
                .add_source(folder)
                .state_handler(
                    {
                        "the preview is usable": prepare_valid,
                        "the preview has expired": prepare_expired,
                    },
                    teardown=False,
                )
                .verify()
            )
        finally:
            server.shutdown()
            thread.join()


if __name__ == "__main__":
    with TemporaryDirectory() as scratch:
        folder = Path(scratch)
        # Identical HTTP requests need separate mock runs because only the
        # provider verifier runs the state callbacks.
        write_contract(folder, "view usable preview", "the preview is usable", READY, ("play", "clip-101"))
        write_contract(folder, "view expired preview", "the preview has expired", EXPIRED, ("refresh", None))
        verify_provider(folder, "--simulate-regression" in sys.argv)
```

## Run the checks

In a Python virtual environment, use the tested Pact Python version.

```sh
python -m pip install pact-python==3.4.1
python preview_pact.py
```

Both interactions should pass. Now simulate the regression where the adapter returns a success response for an expired preview.

```sh
python preview_pact.py --simulate-regression
```

The verifier exits with an error for the expired interaction because it expected HTTP `410` and received `200`. The usable interaction still passes. No credentials, Pact Broker, or real expiry delay are required.

When adapting this to a service that calculates expiry, inject a fixed clock or seed the backing store in the provider-state handler. Give the UI an explicit refresh action and verify the behaviour it relies on. Codex assisted with drafting and checking the example.

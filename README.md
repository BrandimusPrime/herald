# HERALD

A live Nostr globe. Events from a relay land on a Three.js earth. Notes, reposts, reactions, zaps, and follows each have a color.

![HERALD, live on wss://nos.lol](herald.png)

The default relay is `wss://nos.lol`. Open the page with `?relay=` set to another socket to watch that one instead. The map is the `countries.geojson` in this repo, with two public fallbacks if that file is missing.

Serve the folder and open the page. The script is a module, so a `file://` open will not load it.

```bash
python3 -m http.server 8787
```

Then open http://127.0.0.1:8787/

`1`–`6` filter kinds. Space holds the spin. Click a node. `[` and `]` change the side tabs.

`mycelium-window` is the desktop window. It loads http://127.0.0.1:8787/?clear=1 in a transparent GTK view, so the globe sits on the desktop. A second launch focuses the window that is already open.

The page watches a relay. It does not publish.

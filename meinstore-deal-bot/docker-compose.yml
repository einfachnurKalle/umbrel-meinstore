
"""Deal-Bot: RSS -> Telegram. Nur Python-Standardbibliothek, keine Abhängigkeiten.
Token und Einstellungen liegen in /data/config.json (nur auf dem Gerät)."""
import html
import json
import os
import threading
import time
import urllib.error
import urllib.parse
import urllib.request
import xml.etree.ElementTree as ET
from http.server import BaseHTTPRequestHandler, ThreadingHTTPServer

DATA = os.environ.get("DATA_DIR", "/data")
CFG_FILE = os.path.join(DATA, "config.json")
SEEN_FILE = os.path.join(DATA, "seen.json")
ATOM = "{http://www.w3.org/2005/Atom}"
UA = "Mozilla/5.0 (compatible; deal-bot/0.1)"

DEFAULTS = {
    "token": "",
    "chat_id": "@meinedeals",
    "feeds": "https://www.mydealz.de/rss/gruppe/gaming",
    "keywords": "",
    "interval_min": 15,
    "max_per_run": 3,
    "footer": "",
    "active": False,
}

lock = threading.Lock()
log_lines = []


def log(msg):
    line = time.strftime("%d.%m. %H:%M:%S ") + msg
    print(line, flush=True)
    log_lines.append(line)
    del log_lines[:-30]


def load_json(path, default):
    try:
        with open(path, encoding="utf-8") as f:
            return json.load(f)
    except Exception:
        return default


def save_json(path, obj):
    os.makedirs(DATA, exist_ok=True)
    tmp = path + ".tmp"
    with open(tmp, "w", encoding="utf-8") as f:
        json.dump(obj, f, ensure_ascii=False)
    os.chmod(tmp, 0o600)
    os.replace(tmp, path)


def load_cfg():
    cfg = dict(DEFAULTS)
    cfg.update(load_json(CFG_FILE, {}))
    return cfg


def tg_send(cfg, text):
    url = "https://api.telegram.org/bot%s/sendMessage" % cfg["token"]
    body = json.dumps({"chat_id": cfg["chat_id"], "text": text, "parse_mode": "HTML"}).encode()
    req = urllib.request.Request(url, body, {"Content-Type": "application/json", "User-Agent": UA})
    try:
        with urllib.request.urlopen(req, timeout=20):
            return True, ""
    except urllib.error.HTTPError as e:
        detail = e.read().decode(errors="ignore")[:200]
        return False, "Telegram HTTP %s: %s" % (e.code, detail)
    except Exception as e:
        return False, "Telegram-Fehler: " + type(e).__name__


def fetch_feed(url):
    req = urllib.request.Request(url, headers={"User-Agent": UA})
    with urllib.request.urlopen(req, timeout=20) as r:
        raw = r.read(2_000_000)
    root = ET.fromstring(raw)
    items = []
    for it in root.iter("item"):
        link = (it.findtext("link") or "").strip()
        guid = (it.findtext("guid") or link).strip()
        items.append({"title": (it.findtext("title") or "").strip(), "link": link, "guid": guid})
    for it in root.iter(ATOM + "entry"):
        el = it.find(ATOM + "link")
        link = (el.get("href") if el is not None else "") or ""
        guid = (it.findtext(ATOM + "id") or link).strip()
        items.append({"title": (it.findtext(ATOM + "title") or "").strip(), "link": link.strip(), "guid": guid})
    return [i for i in items if i["title"] and i["link"].startswith("http")]


def run_once(cfg):
    with lock:
        seen = load_json(SEEN_FILE, {})
        kws = [k.strip().lower() for k in cfg["keywords"].split(",") if k.strip()]
        new = []
        for url in [u.strip() for u in cfg["feeds"].splitlines() if u.strip()]:
            try:
                items = fetch_feed(url)
            except Exception as e:
                log("Feed-Fehler (%s): %s" % (url[:60], type(e).__name__))
                continue
            for it in items:
                if it["guid"] in seen:
                    continue
                if kws and not any(k in it["title"].lower() for k in kws):
                    seen[it["guid"]] = 1
                    continue
                new.append(it)
        try:
            limit = max(1, int(cfg["max_per_run"]))
        except ValueError:
            limit = 3
        to_post, skipped = new[:limit], new[limit:]
        for it in skipped:  # alte Deals nicht nachposten (verhindert Flut beim Start)
            seen[it["guid"]] = 1
        posted = 0
        for it in reversed(to_post):
            text = '<b>%s</b>\n<a href="%s">Zum Deal</a>' % (
                html.escape(it["title"]), html.escape(it["link"], quote=True))
            if cfg["footer"].strip():
                text += "\n\n" + html.escape(cfg["footer"].strip())
            ok, err = tg_send(cfg, text)
            if not ok:
                log(err)
                break
            seen[it["guid"]] = 1
            posted += 1
            time.sleep(3)
        save_json(SEEN_FILE, dict(list(seen.items())[-2000:]))
        log("Durchlauf fertig: %d neu gepostet, %d übersprungen" % (posted, len(skipped)))


def worker():
    last = 0
    while True:
        cfg = load_cfg()
        try:
            every = max(5, int(cfg["interval_min"])) * 60
        except ValueError:
            every = 900
        if cfg["active"] and cfg["token"] and cfg["chat_id"] and time.time() - last >= every:
            last = time.time()
            try:
                run_once(cfg)
            except Exception as e:
                log("Unerwarteter Fehler: " + type(e).__name__)
        time.sleep(15)


def e(s):
    return html.escape(str(s), quote=True)


def page():
    c = load_cfg()
    status = "gespeichert (versteckt)" if c["token"] else "noch nicht gesetzt"
    return """<!doctype html><html lang="de"><meta charset="utf-8">
<meta name="viewport" content="width=device-width,initial-scale=1"><title>Deal Bot</title>
<style>body{font-family:system-ui,sans-serif;max-width:640px;margin:2rem auto;padding:0 1rem;color:#eee;background:#111}
input,textarea{width:100%%;padding:.5rem;margin:.2rem 0 1rem;background:#222;color:#eee;border:1px solid #444;border-radius:6px;box-sizing:border-box}
button{padding:.6rem 1rem;margin-right:.5rem;border-radius:6px;border:0;background:#4a7;color:#fff;cursor:pointer}
pre{background:#222;padding:.7rem;border-radius:6px;white-space:pre-wrap;font-size:.8rem}</style>
<h1>Deal Bot</h1>
<form method="post" action="/save">
<label>Telegram-Bot-Token (%s). Leer lassen = unverändert</label>
<input type="password" name="token" autocomplete="off">
<label>Kanal (z. B. @meinedeals)</label><input name="chat_id" value="%s">
<label>RSS-Feeds (einer pro Zeile)</label><textarea name="feeds" rows="3">%s</textarea>
<label>Stichwörter, kommagetrennt (leer = alle Deals)</label><input name="keywords" value="%s">
<label>Prüfintervall in Minuten (mind. 5)</label><input name="interval_min" value="%s">
<label>Max. Posts pro Durchlauf</label><input name="max_per_run" value="%s">
<label>Zusatztext unter jedem Post (z. B. Werbekennzeichnung)</label><input name="footer" value="%s">
<label><input type="checkbox" name="active" value="1" style="width:auto" %s> Bot aktiv</label><br><br>
<button>Speichern</button></form><br>
<form method="post" action="/test" style="display:inline"><button>Testnachricht senden</button></form>
<form method="post" action="/run" style="display:inline"><button>Jetzt prüfen</button></form>
<h3>Protokoll</h3><pre>%s</pre></html>""" % (
        e(status), e(c["chat_id"]), e(c["feeds"]), e(c["keywords"]), e(c["interval_min"]),
        e(c["max_per_run"]), e(c["footer"]), "checked" if c["active"] else "",
        e("\n".join(reversed(log_lines)) or "noch leer"))


class H(BaseHTTPRequestHandler):
    def log_message(self, *a):
        pass

    def send_page(self):
        body = page().encode()
        self.send_response(200)
        self.send_header("Content-Type", "text/html; charset=utf-8")
        self.send_header("Content-Length", str(len(body)))
        self.end_headers()
        self.wfile.write(body)

    def do_GET(self):
        self.send_page()

    def do_POST(self):
        n = min(int(self.headers.get("Content-Length", 0)), 20000)
        form = urllib.parse.parse_qs(self.rfile.read(n).decode(), keep_blank_values=True)
        get = lambda k: form.get(k, [""])[0].strip()
        c = load_cfg()
        if self.path == "/save":
            if get("token"):
                c["token"] = get("token")
            c["chat_id"] = get("chat_id")
            c["feeds"] = form.get("feeds", [""])[0].strip()
            c["keywords"] = get("keywords")
            c["interval_min"] = get("interval_min") or 15
            c["max_per_run"] = get("max_per_run") or 3
            c["footer"] = get("footer")
            c["active"] = "active" in form
            save_json(CFG_FILE, c)
            log("Einstellungen gespeichert")
        elif self.path == "/test":
            ok, err = tg_send(c, "✅ Testnachricht vom Deal Bot") if c["token"] else (False, "Kein Token gesetzt")
            log("Testnachricht gesendet" if ok else "Test fehlgeschlagen: " + err)
        elif self.path == "/run":
            threading.Thread(target=lambda: run_once(c), daemon=True).start()
            log("Manueller Durchlauf gestartet")
        self.send_response(303)
        self.send_header("Location", "/")
        self.end_headers()


if __name__ == "__main__":
    os.makedirs(DATA, exist_ok=True)
    threading.Thread(target=worker, daemon=True).start()
    log("Deal Bot gestartet")
    ThreadingHTTPServer(("0.0.0.0", 8080), H).serve_forever()

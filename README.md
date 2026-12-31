# monitor.py
monitor.yml 
.github/workflows/monitor.yml
"""Emails you when a public substitution entry appears for Two Oceans 2027.

Usage:  python monitor.py          check once
        python monitor.py --loop   check every few minutes until stopped
        python monitor.py --test   send a test email
"""
import html
import json
import os
import random
import re
import smtplib
import sys
import time
import urllib.request
from email.message import EmailMessage
from pathlib import Path

URL = "https://enter.twooceansmarathon.org.za/two-oceans-2027/substitutions"
MY_EMAIL = "ammaarah03@gmail.com"
STATE_FILE = Path(__file__).with_name("state.json")
INTERVAL = 180  # seconds between checks in --loop mode
# Which races to watch: "Half", "Ultra" or "Half,Ultra"
RACES = [r.strip().title() for r in (os.getenv("RACES") or "Half,Ultra").split(",")]


def send_email(subject, body):
    sender = os.getenv("SMTP_USER") or MY_EMAIL
    msg = EmailMessage()
    msg["Subject"] = subject
    msg["From"] = sender
    msg["To"] = os.getenv("EMAIL_TO") or MY_EMAIL
    msg.set_content(body)
    with smtplib.SMTP_SSL(os.getenv("SMTP_HOST") or "smtp.gmail.com", 465, timeout=30) as smtp:
        smtp.login(sender, os.environ["SMTP_PASSWORD"])
        smtp.send_message(msg)


def parse_counts(page):
    page = re.sub(r"(?is)<(script|style)\b.*?</\1>|<!--.*?-->", " ", page)
    text = " ".join(html.unescape(re.sub(r"<[^>]+>", " ", page)).split())
    counts = {}
    for race in RACES:
        match = re.search(rf"{race} Marathon Entries available (\d+)", text, re.I)
        if not match:
            raise ValueError(f"Could not find the {race} count; the page may have changed")
        counts[race] = int(match.group(1))
    return counts


def fetch_counts():
    request = urllib.request.Request(
        URL, headers={"User-Agent": "Mozilla/5.0 (personal substitution notifier)",
                      "Cache-Control": "no-cache"})
    with urllib.request.urlopen(request, timeout=30) as response:
        return parse_counts(response.read().decode("utf-8", errors="replace"))


def load_state():
    try:
        return json.loads(STATE_FILE.read_text())
    except (OSError, ValueError):
        return {"counts": {}, "failures": 0}


def check():
    state = load_state()
    try:
        counts = fetch_counts()
    except Exception as error:
        state["failures"] += 1
        print(f"Check failed ({state['failures']} in a row): {error}")
        if state["failures"] == 5:
            send_email("Two Oceans monitor is NOT working",
                       f"5 checks in a row failed.\nLast error: {error}\nCheck manually: {URL}")
        STATE_FILE.write_text(json.dumps(state))
        return False

    print(time.strftime("%Y-%m-%d %H:%M:%S"), counts)
    new = {r: n for r, n in counts.items() if n > state["counts"].get(r, 0)}
    if new:
        lines = "\n".join(f"{r} Marathon: {n} available" for r, n in new.items())
        # If sending fails, state is not saved, so the next check tries again.
        send_email("Two Oceans substitution entry available!",
                   f"{lines}\n\nClaim it now: {URL}\n\n"
                   "You have 1 hour to finish screening and click Pay now in EasyReg,\n"
                   "then pay by midnight SAST.")
    STATE_FILE.write_text(json.dumps({"counts": counts, "failures": 0}))
    return True


if __name__ == "__main__":
    if "--test" in sys.argv:
        send_email("Two Oceans monitor test", f"Email works. Watching {URL}")
    elif "--loop" in sys.argv:
        while True:
            try:
                check()
            except Exception as error:
                print(f"Email failed: {error}")
            time.sleep(INTERVAL + random.randint(0, 30))
    else:
        sys.exit(0 if check() else 1)
        sys.exit(0 if check() else 1)

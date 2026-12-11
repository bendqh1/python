The script below requires `psutil` `pywinauto`. 

## Script

```py
import time
import ctypes
from urllib.parse import urlparse

import psutil
from pywinauto import Desktop
from pywinauto.keyboard import send_keys

ALLOWED = {
    "bing.com",
    "duckduckgo.com",
    "google.com",
    "copilot.com",
    "grok.com",
    "chatgpt.com",
    "grokipedia.com",
    "lexilogos.com",
    "large-type.com",
    "github.com",
    "gog.com",
    "gogalaxy.com",
    "zdoom.org",
    "amazon.com",
    "ebay.com",
    "aliexpress.com",
    "shopee.co.th",
    "lazada.co.th",
}

BROWSERS = {
    "chrome.exe",
    "msedge.exe",
    "firefox.exe",
    "brave.exe",
    "opera.exe",
    "vivaldi.exe",
}

user32 = ctypes.windll.user32

def foreground_window():
    return user32.GetForegroundWindow()

def process_name(hwnd):
    pid = ctypes.c_ulong()
    user32.GetWindowThreadProcessId(hwnd, ctypes.byref(pid))

    try:
        return psutil.Process(pid.value).name().lower()
    except (psutil.Error, ValueError):
        return ""

def is_allowed(url):
    try:
        host = (urlparse(url).hostname or "").lower()
        host = host.removeprefix("www.")

        return any(
            host == domain or host.endswith("." + domain)
            for domain in ALLOWED
        )
    except Exception:
        return False

def get_browser_url(hwnd):
    try:
        window = Desktop(backend="uia").window(handle=hwnd)

        for control in window.descendants():
            try:
                if control.element_info.control_type not in (
                    "Edit", "ComboBox"
                ):
                    continue

                value = control.get_value()

                if value and value.startswith(("http://", "https://")):
                    return value

            except Exception:
                continue

    except Exception:
        pass

    return None

def block_current_page(hwnd):
    if foreground_window() != hwnd:
        return

    window = Desktop(backend="uia").window(handle=hwnd)
    window.set_focus()

    send_keys("^l")
    send_keys("about:blank{ENTER}", pause=0.01)

    print("Blocked unauthorized website.")

print("Website Guard running...")

while True:
    try:
        hwnd = foreground_window()

        if hwnd and process_name(hwnd) in BROWSERS:
            url = get_browser_url(hwnd)

            if url and not is_allowed(url):
                print("Unauthorized:", url)
                block_current_page(hwnd)

        time.sleep(0.25)

    except KeyboardInterrupt:
        break

    except Exception as error:
        print("Monitoring error:", error)
        time.sleep(1)
```

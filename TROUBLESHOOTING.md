# Probleemoplossing — browser opent, 127.0.0.1 werkt niet

Deze gids helpt wanneer Chromium na installatie wél opstart, maar **`http://127.0.0.1`** (of een “niet bereikbaar”-melding) toont in plaats van de setup-pagina met QR-code.

Repository: [martijntenpas/meldingsmonitor-kiosk](https://github.com/martijntenpas/meldingsmonitor-kiosk)

---

## Wat er gebeurt

Na installatie start **Chromium** automatisch en opent meestal **`http://127.0.0.1/display`** (setup met QR-code).

Die pagina komt **niet** uit de browser zelf, maar van de lokale **provisioning-webserver**:

| Onderdeel | Rol |
| --- | --- |
| `mm-kiosk-web.service` | systemd-service |
| Flask-app in `/opt/meldingsmonitor-kiosk/web` | instellingenpagina |
| Standaard poort | **80** (`web_port` in config) |

Als de browser opent maar `127.0.0.1` niet laadt, draait die service vrijwel zeker **niet** (of poort 80 is niet bereikbaar).

**Let op:** vanaf telefoon/laptop gebruik je **`http://<ip-adres-van-het-apparaat>/`**, niet `127.0.0.1`. `127.0.0.1` is alleen op het kiosk-apparaat zelf bedoeld voor Chromium.

---

## Stap 1: via SSH controleren

Op de Pi of mini-PC (zelfde netwerk; IP via router, `ping meldingsmonitor.local`, enz.):

```bash
ssh gebruiker@<ip-adres>
```

### Snelle checks

```bash
# Health-endpoint (verwacht: HTTP 200)
curl -v http://127.0.0.1/api/health

# Service-status (verwacht: active (running))
sudo systemctl status mm-kiosk-web --no-pager

# Recente fouten in de log
sudo journalctl -u mm-kiosk-web -n 50 --no-pager

# Volledige kiosk-diagnose
sudo bash /opt/meldingsmonitor-kiosk/scripts/mm-kiosk-diagnose.sh
```

---

## Stap 2: veelvoorkomende oorzaken en fixes

### A) Installatie niet (volledig) afgerond

Alleen `git clone` is niet genoeg. Op het apparaat:

```bash
cd ~/meldingsmonitor-kiosk   # of waar de clone staat
sudo bash scripts/install.sh
sudo reboot
```

`install.sh` kopieert naar **`/opt/meldingsmonitor-kiosk`**, maakt de Python-venv aan, start **`mm-kiosk-web`** via `mm-kiosk-start-provisioning.sh` en **breekt af** als poort 80 niet gezond is.

### B) Service gestopt of crasht

```bash
sudo bash /opt/meldingsmonitor-kiosk/scripts/mm-kiosk-start-provisioning.sh
```

Of handmatig:

```bash
sudo systemctl daemon-reload
sudo systemctl enable mm-kiosk-web
sudo systemctl restart mm-kiosk-web
curl http://127.0.0.1/api/health
sudo reboot
```

### C) Poort 80 bezet (andere webserver)

```bash
sudo ss -tlnp | grep ':80'
```

Staat daar iets anders dan de kiosk (Python/Flask)? Stop of verwijder het conflicterende programma, start daarna opnieuw:

```bash
sudo systemctl restart mm-kiosk-web
```

### D) Python-venv of dependencies mislukt tijdens install

```bash
ls -la /opt/meldingsmonitor-kiosk/web/.venv/bin/python
sudo /opt/meldingsmonitor-kiosk/web/.venv/bin/pip list | grep -i flask
```

Ontbreekt `.venv` of Flask → opnieuw **`sudo bash scripts/install.sh`** (internet vereist).

### E) `/opt/meldingsmonitor-kiosk` ontbreekt of is incompleet

```bash
ls /opt/meldingsmonitor-kiosk/scripts/mm-kiosk-run-web.sh
```

Bestand ontbreekt → installatie opnieuw draaien (zie A).

---

## Stap 3: scherm werkend krijgen zonder lokale setup-pagina

Als je **via SSH** al de kazernescherm-URL hebt, kan Chromium direct MeldingsMonitor openen (zonder `127.0.0.1`):

```bash
sudo bash /opt/meldingsmonitor-kiosk/scripts/mm-kiosk-set-homepage.sh \
  "https://meldingsmonitor.nl/kazernescherm/JOUW_KEY" complete
sudo reboot
```

Voor **WiFi wijzigen** en de webinterface later is **`mm-kiosk-web` alsnog nodig** — los de service daarom alsnog op met stap 1 en 2.

---

## Widgets blijven op "Gegevens laden..." staan

Het kazernescherm zelf laadt, maar widgets zoals **oefeningen**, **recente meldingen regio** en **statistieken** blijven een loader tonen. Die widgets worden na het openen van de pagina apart opgehaald via `/api/station-screens/<key>/incidents`. Mislukt dat verzoek, dan blijft de loader staan.

Sinds de update van het kazernescherm verschijnt na drie mislukte pogingen een melding met de reden (`time-out`, `geen verbinding`, `HTTP 4xx/5xx` of `weergavefout`). Controleer op de kiosk:

```bash
# Klok: moet "System clock synchronized: yes" tonen en de juiste tijd
timedatectl

# API vanaf de kiosk zelf (vervang JOUW_KEY)
curl -sS -o /dev/null -w "%{http_code} %{time_total}s\n" \
  "https://meldingsmonitor.nl/api/station-screens/JOUW_KEY/incidents"

# Browserlog: wachtte de kiosk op internet en klok?
tail -n 30 /var/log/mm-kiosk-browser.log
```

Wil je de browserconsole zien? Start Chromium tijdelijk met `--remote-debugging-port=9222`, maak vanaf je laptop een tunnel met `ssh -L 9222:127.0.0.1:9222 gebruiker@<ip>` en open `chrome://inspect` in Chrome op je laptop.

---

## Info voor ondersteuning

Stuur bij vragen het resultaat van:

1. `sudo systemctl status mm-kiosk-web --no-pager`
2. `sudo journalctl -u mm-kiosk-web -n 30 --no-pager`
3. `curl -v http://127.0.0.1/api/health`
4. `sudo ss -tlnp | grep ':80'`

---

## Zie ook

- [README.md](README.md) — installatie, updates, diagnose-commando’s
- Architectuur: `mm-kiosk-web.service` → poort 80; Chromium via autostart op HDMI

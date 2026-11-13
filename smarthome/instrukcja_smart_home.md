# Inteligentny dom: Home Assistant Yellow + Deimic One Master 3.0 + serwer MCP dla asystenta AI

*Instrukcja krok po kroku, stan na 14.11.2026. Źródła podane są przy każdym kroku i zebrane na końcu.*

> **Legenda:** ✅ potwierdzone w oficjalnej dokumentacji · ⚠️ potwierdzone częściowo albo tylko w źródłach pobocznych · ❓ brak publicznej informacji, trzeba to uzupełnić

---

## 0. Co będzie potrzebne

- Home Assistant Yellow (wersja Standard z fabrycznym CM4 albo Kit z własnym modułem CM4/CM5).
- Zasilacz 12 V / 2 A **albo** router/switch z PoE na porcie, do którego podłączysz Yellow (dotyczy wersji PoE).
- Kabel Ethernet. Dla wersji Kit także kabel USB‑C obsługujący transmisję danych i komputer.
- Moduł Deimic One Master 3.0 podłączony do tej samej sieci LAN, komputer z Windows z programem **Deimic Configurator** i dane dostępowe do systemu Deimic.
- Opcjonalnie: subskrypcja Home Assistant Cloud (Nabu Casa) do zdalnego dostępu, potrzebna przy chmurowych asystentach AI.

---

## 1. Podstawowa konfiguracja Home Assistant Yellow

### 1.1 Montaż modułu obliczeniowego (tylko wersja Kit) ✅
Wersja **Standard** ma fabrycznie zamontowany CM4 z zainstalowanym systemem, więc przejdź od razu do 1.3.

W wersji **Kit z CM5** (dla CM4 procedura jest analogiczna, osobny poradnik):
1. Uziem się (dotknij blatu albo użyj maty ESD). Odkręć 4 śruby na spodzie obudowy i zdejmij górną część.
2. Połóż płytę złączami w prawo. Ustaw CM5 napisem „Raspberry Pi” po prawej i dociśnij go na obu długich krawędziach, aż kliknie.
3. Naklej termopady i zamocuj radiator na dwa plastikowe kołki. Używaj **wyłącznie** śrub z woreczka z napisem CM5, bo inne mogą uszkodzić moduł.

### 1.2 Wgranie Home Assistant OS na eMMC (tylko Kit) ✅
1. Zainstaluj na komputerze **rpiboot**, ale jeszcze go nie uruchamiaj.
2. Zworkę **JP1** ustaw na **USB**. Połącz Yellow z komputerem kablem USB‑C.
3. Przytrzymaj przycisk **recovery**, podłącz zasilanie (wtyk 12 V albo kabel PoE) i puść przycisk. Powinna świecić tylko czerwona dioda.
4. Uruchom rpiboot. W systemie Windows wybierz z menu Start „rpiboot‑CM4‑CM5 – Mass Storage Gadget”, a pytania o formatowanie dysku zamykaj przyciskiem *Anuluj*. Na Linux/macOS użyj polecenia `sudo ./rpiboot -d mass-storage-gadget64`. Po kilku sekundach zamiga żółta dioda, a potem świecić będzie tylko zielona.
5. W **Raspberry Pi Imager** wybierz: *Other specific-purpose OS → Home automation → Home Assistant → Home Assistant OS x.y (Yellow)*, jako nośnik wskaż moduł i kliknij *Write*.
6. Odłącz USB i zasilanie, przestaw **JP1 na UART** i złóż obudowę.

Źródło: [Nabu Casa – Home Assistant Yellow Kit with CM5](https://support.nabucasa.com/hc/en-us/articles/25606333033501-Home-Assistant-Yellow-Kit-with-CM5)

### 1.3 Zasilanie i sieć ✅
- Podłącz kabel Ethernet do routera lub switcha z dostępem do internetu.
- **PoE:** zasilanie idzie tym samym kablem, ale port musi obsługiwać PoE. **Bez PoE:** podłącz zasilacz 12 V.
- Zalecenie: w routerze przypisz Yellow **stały adres IP** (rezerwacja DHCP). Moduł Deimic też powinien mieć stały adres, domyślnie jest to 192.168.1.99 ([baza wiedzy Deimic](https://bazawiedzy.deimic.pl/)). Oba urządzenia powinny być w tej samej podsieci.

### 1.4 Pierwsze uruchomienie i onboarding ✅
1. Pierwszy start może potrwać do kilkunastu minut, bo system pobiera aktualizacje.
2. Na komputerze otwórz **http://homeassistant.local:8123**. Jeśli nazwa nie działa, wpisz `http://<IP-Yellow>:8123`. Możesz też użyć aplikacji Home Assistant na iPhone'a, która sama wykryje serwer.
3. Kreator onboardingu poprowadzi cię przez utworzenie **konta właściciela**, czyli twojego głównego konta administratora z silnym hasłem, a potem lokalizacji, strefy czasowej (Europe/Warsaw), jednostek i wykrytych urządzeń.
4. Po zalogowaniu włącz **uwierzytelnianie wieloskładnikowe** dla konta właściciela (profil → zakładka *Security*).

Źródła: [Onboarding](https://www.home-assistant.io/getting-started/onboarding/), [Nabu Casa – Yellow, sekcja Setting up](https://support.nabucasa.com/hc/en-us/articles/25606333033501-Home-Assistant-Yellow-Kit-with-CM5), [problem z homeassistant.local](https://yellow.home-assistant.io/)

### 1.5 Aktualizacje ✅
- Wejdź w **Settings → Updates** (w polskim interfejsie *Ustawienia → Aktualizacje*) i zainstaluj kolejno Home Assistant OS, Core i aplikacje (dawniej „dodatki”).
- **Ważne dla kroku 3:** Marketplace i wygodne włączanie serwera MCP wymagają aktualnej wersji. Upewnij się, że masz **Home Assistant 2026.11.x**, wydany 4.11.2026.
- Przed każdą dużą aktualizacją zrób kopię zapasową (patrz niżej).

### 1.6 Kopie zapasowe ✅
- Wejdź w **Settings → System → Backups** i skonfiguruj automatyczne kopie. **Zapisz klucz szyfrowania** w menedżerze haseł, bo bez niego kopii nie da się odtworzyć.
- Ustaw lokalizację poza urządzeniem: Home Assistant Cloud, udział sieciowy (NAS) albo inną lokalizację.

Źródła: [Creating a backup of Home Assistant Yellow](https://yellow.home-assistant.io/), [Backup w HA](https://www.home-assistant.io/integrations/backup/), [Common tasks – kopie zapasowe](https://www.home-assistant.io/common-tasks/general/)

### 1.7 Zigbee / Thread (opcjonalnie) ✅
- Yellow ma wbudowane radio, które fabrycznie pracuje z **Zigbee** (integracja ZHA). Można je przełączyć na **Thread** (Matter‑over‑Thread), ale wtedy przestaje obsługiwać Zigbee. Nabu Casa ma osobny poradnik „Switching from Zigbee to Thread support” na [stronie Yellow](https://yellow.home-assistant.io/).
- **Do samego Deimica radio nie jest potrzebne**, bo Deimic łączy się przez LAN (MQTT/Modbus TCP). Zigbee/Thread przyda się tylko do dodatkowych czujników bezprzewodowych.

---

## 2. Integracja Deimic One Master 3.0 z Home Assistant

### 2.1 Co faktycznie wiadomo (stan 14.11.2026)
| Kwestia | Stan |
|---|---|
| Deimic deklaruje „Integrację z Home Assistant” dla One Master 3.0 | ✅ [deimic.pl – produkt One Master](https://deimic.pl/produkt-onemaster/) |
| One Master 3.0 obsługuje Modbus RTU/TCP, TCP, UDP i **MQTT** | ✅ [Instrukcja Master 3.0 (PDF)](https://deimic.pl/wp-content/uploads/2025/08/Instrukcja_Master.pdf) |
| One Master V3 ma **wbudowany broker MQTT (mosquitto) i klienta MQTT** | ✅ Instrukcja Master 3.0, s. 68, oraz [„Opis MQTT.pdf” (Deimic)](https://deimic.pl/link/9772.html) |
| MQTT działa tylko w One Master V3 (produkcja od III kw. 2021) i nowszych | ✅ „Opis MQTT.pdf” |
| Aplikacja Deimic ma w menu „Narzędzia” pozycję „Home Assistant”, która **otwiera zewnętrzną aplikację Home Assistant** | ✅ [Instrukcja aplikacji Deimic 1.1 (PDF)](http://deimic.pl/wp-content/uploads/2025/08/Instrukcja-1.1.pdf) |
| Oficjalna integracja Deimic w HA (na liście integracji / w Marketplace) | ❓ nie znaleziono |
| Gotowy custom component na GitHubie | ❓ nie znaleziono. Jedyny projekt społeczności, [EnderASz/DeimicPi](https://github.com/EnderASz/DeimicPi), jest porzucony od 2022 r. i nie jest integracją HA |
| MQTT Discovery (automatyczne tworzenie encji w HA) | ❓ dokumentacja Deimic go nie wymienia, więc najpewniej encje trzeba zdefiniować ręcznie |
| Oficjalna instrukcja „Deimic → Home Assistant” krok po kroku | ❓ **niedostępna publicznie. Deimic obiecał ją przesłać mailem (styczeń)** |

### 2.2 Instrukcja od Deimic (do uzupełnienia)
> **[PLACEHOLDER – INSTRUKCJA DEIMIC]**
> Szczegółowe kroki integracji One Master 3.0 z Home Assistant ma przesłać Deimic (obietnica mailowa ze stycznia). Prośba wysłana na biuro@deimic.pl w dniu: [data]. Po otrzymaniu odpowiedzi wklej tu jej kroki. **Kroki Deimic mają pierwszeństwo przed wariantem z punktu 2.3.**
> - Wymagana wersja oprogramowania modułu / konfiguratora: [uzupełnić]
> - Sposób integracji (MQTT / dedykowana integracja / inny): [uzupełnić]
> - Dane logowania do brokera MQTT na module: [uzupełnić]
> - Czy jest MQTT Discovery: [uzupełnić]

### 2.3 Wariant tymczasowy: integracja przez MQTT na podstawie publicznej dokumentacji Deimic ⚠️
Opis tematów MQTT pochodzi z oficjalnego dokumentu Deimic. Przykłady YAML poniżej przygotowałem na tej podstawie, **nie były testowane na twoim module**.

**A. Włączenie MQTT na module Deimic** (według „Opis MQTT.pdf”)
1. Uruchom Deimic Configurator i połącz się z systemem.
2. Przejdź do sekcji **„moduły i update”**. Przy pozycjach **mosquitto** (serwer MQTT) i **DeimicMqttClient** (klient MQTT) kliknij **zainstaluj**.
3. Zamknij konfigurator i połącz się ponownie. Po lewej pojawi się opcja **„Mqtt”** z konfiguracją klienta: domyślnie łączy się on z lokalnym brokerem na module, ale można wskazać zewnętrzny serwer, użytkownika, hasło i **prefiks tematów**.
4. Test: w programie **MQTT Explorer** połącz się z `IP-modułu-Deimic:1883` i sprawdź, czy pojawiają się tematy `system/...`.

**B. Wybór brokera, czyli dwie możliwości**
- **B1 (prostsza):** HA łączy się bezpośrednio z brokerem na module Deimic (`IP-Deimic`, port 1883).
- **B2 (bardziej elastyczna):** w HA instalujesz aplikację **Mosquitto broker** (*Settings → Apps → Install app*; przed HA 2026.2 była to ścieżka *Settings → Add-ons → Add-on store*), tworzysz w HA osobnego użytkownika, np. `deimic`, a w konfiguratorze Deimic, w sekcji „Mqtt”, kierujesz klienta na `IP-Yellow:1883` z tym loginem.

**C. Dodanie integracji MQTT w HA** ✅
*Settings → Devices & services → Add Integration → MQTT* i podaj adres brokera (B1 albo B2), port 1883 oraz login i hasło. Źródło: [integracja MQTT](https://www.home-assistant.io/integrations/mqtt/).

**D. Struktura tematów Deimic** ✅ (z „Opis MQTT.pdf”, przed tematami może stać ustawiony prefiks)
| Typ | Stan (`.../get`) | Sterowanie (`.../set`) |
|---|---|---|
| `outputs/<nr>` (przekaźniki on/off) | `ON` / `OFF` | `ON` / `OFF` / `TOGGLE` |
| `rollers/<nr>` (rolety) | `UP`, `DOWN`, `RUN_UP`, `RUN_DOWN`, `STOP`… (może dojść `:procent`) | `UP` / `DOWN` / `STOP` / `STEP` / `POSITION:0‑100` |
| `dimmers/<nr>` (LED / 0‑10 V) | liczba 0–100 | `SET:<proc>:<czas_ms>`, np. `SET:100:1000` |
| `inputs/<nr>` (wejścia/przyciski) | `SHORT:0`, `SHORT:1`, `LONG`, `LONG_RELEASE` | — |
| `analog_inputs/<nr>` (np. temperatura) | liczba | — |
| `waterings/<nr>` | `ON` / `OFF` | `ON:<minuty>` / `OFF` |
| `recuperators/<nr>` | `OFF`, `GEAR_1`…`GEAR_4` | to samo |
| `heatings/<nr>` (tylko odczyt) | `OFF`, `ON`, `OVERHEAT`… | — |
| `heatings_temperature_set/<nr>` | temperatura | temperatura (z kropką) |

Pełna ścieżka wygląda tak: `system/<numer_seryjny_modułu>/<typ>/<nr>/get|set`, np. `system/623a0a30/outputs/1/set`.
**Uwaga Deimic:** wiadomości z flagą *retain* są ignorowane, więc w HA ustaw `retain: false`. Numery rolet, ogrzewania itp. nadawane są w kolejności dodawania, dlatego najlepiej przełączyć urządzenie i sprawdzić w MQTT Explorer, który temat się zmienia.

**E. Przykładowa konfiguracja w `configuration.yaml`** ⚠️ (podmień numer seryjny i numery wyjść, po zapisaniu zrestartuj HA albo przeładuj YAML)
```yaml
mqtt:
  switch:
    - name: "Salon – światło"
      unique_id: deimic_623a0a30_out_1
      state_topic: "system/623a0a30/outputs/1/get"
      command_topic: "system/623a0a30/outputs/1/set"
      payload_on: "ON"
      payload_off: "OFF"
      state_on: "ON"
      state_off: "OFF"
      retain: false

  cover:
    - name: "Roleta salon"
      unique_id: deimic_623a0a30_roller_2
      command_topic: "system/623a0a30/rollers/2/set"
      payload_open: "UP"
      payload_close: "DOWN"
      payload_stop: "STOP"
      state_topic: "system/623a0a30/rollers/2/get"
      value_template: >-
        {% set s = value.split(':')[0] %}
        {{ {'UP':'open','DOWN':'closed','RUN_UP':'opening','RUN_DOWN':'closing'}.get(s, 'stopped') }}
      retain: false

  light:
    - name: "LED kuchnia"
      unique_id: deimic_623a0a30_dimmer_0
      schema: template
      command_topic: "system/623a0a30/dimmers/0/set"
      state_topic: "system/623a0a30/dimmers/0/get"
      command_on_template: >-
        {% if brightness is defined %}SET:{{ (brightness / 2.55) | round(0) | int }}:1000{% else %}SET:100:1000{% endif %}
      command_off_template: "SET:0:1000"
      state_template: "{{ 'on' if value | int(0) > 0 else 'off' }}"
      brightness_template: "{{ (value | int(0) * 2.55) | round(0) | int }}"

  sensor:
    - name: "Temperatura salon"
      unique_id: deimic_623a0a30_ai_1
      state_topic: "system/623a0a30/analog_inputs/1/get"
      unit_of_measurement: "°C"
      device_class: temperature
```
Alternatywą dla wybranych urządzeń jest **Modbus TCP** (integracja [Modbus](https://www.home-assistant.io/integrations/modbus/)), ale mapy rejestrów Deimica w roli serwera Modbus nie znalazłem publicznie. ❓

**F. Sprawdzenie:** encje pojawią się w *Settings → Devices & services → Entities*. Przetestuj włączanie i wyłączanie oraz to, czy stan aktualizuje się, gdy użyjesz włącznika ściennego.

---

## 3. Serwer MCP do sterowania domem przez asystenta AI

Masz **dwie sprawdzone drogi**. Wybierz jedną, bo do tego samego celu nie trzeba obu.

| | **A. Wbudowany „Model Context Protocol” (oficjalny)** | **B. HA‑MCP (projekt społeczności)** |
|---|---|---|
| Instalacja | jest w HA od 2025.2, włączasz jednym przyciskiem | z **Marketplace** (HA 2026.11+) albo HACS (HA 2026.8–2026.10) |
| Możliwości | sterowanie encjami udostępnionymi Assist oraz zestaw „Home Assistant” (odczyt stanów, historii, logów, dowolne akcje) | dużo więcej narzędzi administracyjnych (automatyzacje, dashboardy, pliki/YAML, HACS…) |
| Logowanie klienta | OAuth (logujesz się kontem HA) albo token | „Secret URL” (sam adres jest hasłem) albo logowanie HA |
| Wsparcie | oficjalne (Silver quality) | społeczność, ostatnia wersja **v9.2.0 z 12.11.2026** |

### 3.1 Dedykowany użytkownik‑administrator tylko dla MCP ✅
1. Zaloguj się jako właściciel i wejdź w **Settings → People → Add person**.
2. Nazwa, np. `mcp-asystent`. Włącz **Allow login** i **Administrator** (pełny serwer MCP wymaga konta administratora) i nadaj długie, losowe hasło zapisane w menedżerze haseł.
3. Opcja **Local access only**:
   - **włącz**, jeśli klient AI działa w twojej sieci lokalnej (np. HA‑MCP z logowaniem przez konto, aplikacja desktopowa w LAN);
   - **nie włączaj**, jeśli będziesz łączyć chmurowego asystenta (Claude.ai, ChatGPT) przez wbudowany serwer z logowaniem OAuth, bo logowanie przychodzi wtedy z internetu. ⚠️ To mój wniosek z działania tej opcji, nie zdanie z dokumentacji MCP.
4. Nigdy nie podawaj w konfiguracji MCP danych swojego konta właściciela.

### 3.2 Long‑lived access token (dla klientów, które go wymagają) ✅
1. **Zaloguj się jako `mcp-asystent`** (np. w oknie prywatnym przeglądarki).
2. Otwórz profil (nazwa na dole paska bocznego), przejdź do zakładki **Security**, a w sekcji **Long‑lived access tokens** kliknij **Create token** i nadaj mu nazwę, np. `MCP`.
3. Skopiuj token od razu, bo później nie da się go wyświetlić. Przechowuj go w menedżerze haseł i nigdy nie wysyłaj go mailem ani na czacie.
4. Zastosowanie: klient bez OAuth wysyła do wbudowanego serwera nagłówek `Authorization: Bearer <token>`. Endpoint `/api/mcp` korzysta ze standardowego uwierzytelniania HA, co sprawdziłem w kodzie integracji: [mcp_server/http.py](https://github.com/home-assistant/core/blob/dev/homeassistant/components/mcp_server/http.py). Token przydaje się też w HA‑MCP, jeśli nie używasz logowania przez konto.

### 3.3 Droga A: wbudowany serwer „Model Context Protocol” ✅
1. Wejdź w **Settings → System → AI**. Jeśli na karcie **Model Context Protocol** widać przycisk **Enable**, kliknij go. Ręcznie: *Settings → Devices & services → Add Integration → Model Context Protocol*.
2. Przy wybranym adresie kliknij ikonę kopiowania. Zalecany jest **Main URL**, kończący się na `/api/mcp`. W sekcji *Individual URLs* każdy zestaw narzędzi ma osobny adres, np. `/api/mcp/assist` (tylko sterowanie encjami udostępnionymi Assist).
3. **Opcje** (*Settings → Devices & services → Model Context Protocol → Configure*; dotyczą tylko Main URL):
   - **Expose all AI tools**, domyślnie włączone. Wyłącz, jeśli chcesz wybrać tylko część narzędzi.
   - **AI tools**: *Device control* (tylko encje udostępnione Assist) albo *Home Assistant* (wszystko, wymaga administratora).
   - **Require an administrator account**, domyślnie włączone.
   - **Read-only**: tylko narzędzia, które niczego nie zmieniają. Dobre na start.
4. **Adresy połączenia:**
   - lokalny: `http://homeassistant.local:8123/api/mcp` albo `http://<IP-Yellow>:8123/api/mcp`, wyłącznie dla klientów w LAN;
   - zdalny: `https://<twoj-adres>.ui.nabu.casa/api/mcp` (Home Assistant Cloud) albo twój zewnętrzny adres HTTPS. **Chmurowi asystenci (Claude, ChatGPT, także Claude Desktop) łączą się z chmury**, więc HA musi być osiągalny z internetu. Claude Code wymaga HTTPS.
5. **Podłączenie klienta:** w kliencie dodaj własny serwer/connector MCP z tym adresem i wybierz OAuth. Gdy pojawi się okno logowania HA, **zaloguj się jako `mcp-asystent`**. HA obsługuje OAuth 2.0 z PKCE i *Client ID Metadata Documents*, ale nie obsługuje RFC 7591 Dynamic Client Registration.
6. **Rozwiązywanie problemów:** w *Settings → System → Network* adres External/Internal URL musi dokładnie odpowiadać adresowi, którego używa klient. Przy reverse proxy lub tunelu skonfiguruj `trusted_proxies`. Nabu Casa omija te problemy.

Źródło: [Model Context Protocol – dokumentacja HA](https://www.home-assistant.io/integrations/mcp_server/).
⚠️ To, że włączanie jednym przyciskiem w *Settings → System → AI* pojawiło się dopiero w **2026.10**, podaje tylko serwis poboczny ([raspberry.tips](https://raspberry.tips/en/smart-home/home-assistant-mcp-server-ai-setup)). Oficjalna dokumentacja potwierdza samą ścieżkę, ale bez numeru wersji.

### 3.4 Droga B: HA‑MCP, czyli „osobne, automatyczne MCP” ✅
**Instalacja (HA 2026.11 lub nowszy, Marketplace):** ✅ Marketplace jest wbudowany od 2026.11 i zastąpił HACS ([blog 2026.11](https://www.home-assistant.io/blog/2026/11/04/release-202611/), [Marketplace](https://www.home-assistant.io/integrations/marketplace/)).
1. Wejdź w **Settings → Marketplace**, zaakceptuj ostrzeżenie przy pierwszym uruchomieniu i wyszukaj **HA‑MCP** („HA‑MCP — Manage Home Assistant with AI”), a następnie kliknij **Install**. Projekt jest w domyślnym katalogu, więc konto GitHub nie jest potrzebne. Według Marketplace po instalacji od razu otwiera się kreator konfiguracji. Jeśli tak się nie stanie, wejdź w *Settings → Devices & services → Add Integration → HA‑MCP*.
2. Wybierz typ wpisu **HA‑MCP Server**, czyli serwer działający wewnątrz HA (zalecany).
3. W formularzu wpisz **login i hasło konta `mcp-asystent`** (z opcją Local access only, patrz 3.1). HA‑MCP sam utworzy dla siebie token „HA‑MCP Server” i nie zapisze hasła. Alternatywnie wklej token administratora.
4. Sposób połączenia (formularz w tej postaci jest od wersji 9.0.0 z 28.10.2026). Obie opcje są domyślnie wyłączone:
   - **Remote access through Home Assistant → Secret URL**: sam adres jest poświadczeniem, działa przez Nabu Casa albo twój reverse proxy. Później możesz przełączyć na *Home Assistant sign‑in*.
   - **Network access: Local network**: dla klientów w LAN, przez HTTP. Nie wystawiaj tego portu do internetu.
5. Zatwierdź formularz, a serwer wystartuje. **Adres połączenia skopiujesz z ekranu Configure tego wpisu**, a powiadomienie wskaże, gdzie go szukać. Wklej go w kliencie AI. Instrukcje dla konkretnych klientów są w [kreatorze konfiguracji HA‑MCP](https://homeassistant-ai.github.io/ha-mcp/setup/).

**HA 2026.10 lub starszy:** zainstaluj przez **HACS** (wyszukaj „HA‑MCP” i kliknij *Download*), zrestartuj HA i wykonaj kroki 2–5. Na 2026.11+ HACS nie da się już zainstalować, bo został zastąpiony przez Marketplace.
**Alternatywa:** aplikacja (dawniej dodatek) „Home Assistant MCP Server”. Dodajesz repozytorium `https://github.com/homeassistant-ai/ha-mcp` w *Settings → Apps → Install app → ⋮ → Repositories*, a adres serwera (port 9583, losowa ścieżka) odczytujesz z logów aplikacji. **Uruchamiaj tylko jedną instalację HA‑MCP naraz.**

Źródła: [HA‑MCP – FAQ](https://github.com/homeassistant-ai/ha-mcp/blob/master/docs/FAQ.md), [In‑process server](https://github.com/homeassistant-ai/ha-mcp/blob/master/docs/in-process-server.md), [Setup Wizard](https://homeassistant-ai.github.io/ha-mcp/setup/), [Add‑on guide](https://homeassistant-ai.github.io/ha-mcp/guide-addon/)

### 3.5 Udostępnienie encji dla Assist ✅
Dotyczy wbudowanego zestawu *Device control*: asystent widzi tylko encje udostępnione Assist.
1. Wejdź w **Settings → Voice assistants** i otwórz zakładkę **Expose**.
2. Kliknij **Expose entities** i zaznacz encje Deimic (światła, rolety, czujniki).
3. Ustawienie **Expose new entities** (na karcie Assist) jest domyślnie włączone i automatycznie udostępnia m.in. światła, przełączniki i **rolety oraz bramy**. Jeśli nie chcesz, żeby AI otwierało bramę, wyłącz udostępnianie tej encji albo całą opcję.
4. Nadaj encjom czytelne nazwy, aliasy i obszary (pokoje), bo AI lepiej wtedy rozumie polecenia.

Źródło: [Exposing entities to Assist](https://www.home-assistant.io/voice_control/voice_remote_expose_devices/)

### 3.6 Zasady bezpieczeństwa
- Osobne konto dla MCP, nigdy konto właściciela. Konto właściciela zabezpiecz MFA.
- Zacznij od **Read‑only** albo samego *Device control* (`/api/mcp/assist`) i rozszerzaj uprawnienia dopiero, gdy wszystko działa.
- Nie wystawiaj portu 8123 ani portu HA‑MCP bezpośrednio do internetu bez HTTPS. Do zdalnego dostępu używaj Nabu Casa albo reverse proxy z certyfikatem.
- Token i Secret URL traktuj jak hasło. Przy wycieku: unieważnij token (profil `mcp-asystent` → *Security*), wygeneruj nowy Secret URL albo wyłącz konto.
- Nie udostępniaj AI zamków, alarmu (Satel/Jablotron przez Deimic), bram ani zaworów wody bez wyraźnej potrzeby.
- Przed instalacją HA‑MCP zrób kopię zapasową. Projekty z Marketplace działają z pełnym dostępem do systemu i nie są sprawdzane przez zespół HA.
- Regularnie przeglądaj *Settings → System → Logs* i historię działań konta `mcp-asystent`.

---

## 4. Lista kontrolna
- [ ] Yellow uruchomiony, onboarding zakończony, HA w wersji 2026.11.x
- [ ] MFA na koncie właściciela, automatyczne kopie zapasowe, klucz szyfrowania zapisany
- [ ] Stałe IP: Yellow i Deimic (domyślnie 192.168.1.99)
- [ ] Mail do Deimic wysłany, instrukcja wklejona w 2.2
- [ ] MQTT na Deimic włączony, integracja MQTT w HA dodana, encje działają
- [ ] Użytkownik `mcp-asystent` utworzony
- [ ] Serwer MCP (A albo B) włączony, adres skopiowany, klient AI podłączony
- [ ] Encje udostępnione Assist przejrzane, brama, alarm i zamki wyłączone

## 5. Źródła
- Nabu Casa: [Home Assistant Yellow – strona pomocy](https://yellow.home-assistant.io/), [Yellow Kit with CM5](https://support.nabucasa.com/hc/en-us/articles/25606333033501-Home-Assistant-Yellow-Kit-with-CM5)
- Home Assistant: [Onboarding](https://www.home-assistant.io/getting-started/onboarding/), [MQTT](https://www.home-assistant.io/integrations/mqtt/), [Modbus](https://www.home-assistant.io/integrations/modbus/), [Model Context Protocol (serwer)](https://www.home-assistant.io/integrations/mcp_server/), [Marketplace](https://www.home-assistant.io/integrations/marketplace/), [Release 2026.11](https://www.home-assistant.io/blog/2026/11/04/release-202611/), [Expose entities](https://www.home-assistant.io/voice_control/voice_remote_expose_devices/), [HACS → Marketplace](https://www.hacs.xyz/docs/marketplace/)
- Deimic: [One Master 3.0](https://deimic.pl/produkt-onemaster/), [Instrukcja Master 3.0 (PDF)](https://deimic.pl/wp-content/uploads/2025/08/Instrukcja_Master.pdf), [Opis MQTT (PDF, Google Drive)](https://deimic.pl/link/9772.html), [Instrukcja aplikacji 1.1 (PDF)](http://deimic.pl/wp-content/uploads/2025/08/Instrukcja-1.1.pdf), [Baza wiedzy](https://bazawiedzy.deimic.pl/)
- HA‑MCP: [Strona projektu](https://homeassistant-ai.github.io/ha-mcp/), [GitHub](https://github.com/homeassistant-ai/ha-mcp), [FAQ](https://github.com/homeassistant-ai/ha-mcp/blob/master/docs/FAQ.md)

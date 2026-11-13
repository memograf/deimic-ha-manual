# Integracja Deimic Master v3 z Home Assistant przez MQTT

Instrukcja krok po kroku: od dodania integracji MQTT, przez edytor plików i konfigurację urządzeń, po sterowanie domem z iPhone'a (HomeKit) i przez asystenta AI Grok.

## Wymagane
1. Moduł Deimic Master v3 (integracja z Home Assistant jest możliwa tylko w wersji 3.0), podłączony do tej samej sieci lokalnej co Home Assistant.
1. Zainstalowane poniższe aplikacje (zalecany system operacyjny Windows)
   * [MQTT Explorer](https://github.com/thomasnordquist/MQTT-Explorer/releases) – podgląd komunikacji MQTT
   * [DEIMIC Configurator](https://www.deimic.pl/wsparcie,do-pobrania.html) – sprawdzenie, do którego wejścia/wyjścia podłączone jest dane urządzenie
1. Skonfigurowana instancja Home Assistant w sieci lokalnej w wersji HA OS (np. na Raspberry Pi lub Home Assistant Yellow). Instrukcje instalacji można znaleźć [na stronie projektu](https://www.home-assistant.io/installation/).
    > Zalecamy instalację HA OS, dlatego że instalacja typu _container_ nie umożliwia instalowania dodatków (Studio Code Server).
1. Zalecane: stały adres IP modułu Deimic Master oraz Home Assistant (rezerwacja DHCP w routerze). Dzięki temu konfiguracja MQTT nie przestanie działać po restarcie routera.
1. Numer seryjny modułu Master (np. `1a2c1953`) – jest częścią każdego tematu MQTT. Najprościej odczytać go w **MQTT Explorer** po połączeniu z modułem (patrz krok 3).

## Wstęp
Integracja jest możliwa za pośrednictwem protokołu MQTT. Serwer (broker) MQTT działa bezpośrednio na module Deimic Master, więc nie trzeba instalować osobnego brokera w Home Assistant – wystarczy wskazać Home Assistantowi adres modułu.

Moduł Deimic Master ogłasza każdą zmianę stanu w dedykowanym temacie, który może być subskrybowany przez Home Assistant. Komunikacja działa w obie strony, więc Home Assistant może ustawić stan urządzenia na Master (włączyć / wyłączyć światło, otworzyć / zamknąć zasłonę itp.).

Tematy mają stałą budowę:
* `system/<nr seryjny Master>/<typ>/<numer>/get` – aktualny stan urządzenia (odczyt),
* `system/<nr seryjny Master>/<typ>/<numer>/set` – polecenie zmiany stanu (zapis),

gdzie `<typ>` to np. `outputs` (wyjścia przekaźnikowe), `smart_inputs` (wejścia smart) czy `analog_smart_inputs` (czujniki analogowe).

Przebieg instalacji:
1. **Krok 1** – połączenie Home Assistant z brokerem MQTT na module Deimic Master.
1. **Krok 2** – instalacja edytora Studio Code Server do wygodnej edycji plików konfiguracyjnych.
1. **Krok 3** – dodanie urządzeń Deimic w pliku `configuration.yaml`.
1. **Krok 4** – udostępnienie urządzeń w aplikacji Dom na iPhonie (HomeKit Bridge).
1. **Krok 5** – sterowanie domem przez asystenta AI Grok (serwer MCP).

## Krok 1 - dodanie integracji MQTT
1. Należy otworzyć ustawienia, przejść do zakładki "Devices & services" (Urządzenia oraz usługi), a następnie kliknąć "Add integration" (Dodaj integrację) w prawym dolnym rogu.
    ![Home Assistant - settings - add itegration 2](/assets/image.png)
    ![Home Assistant - settings - add itegration 2](/assets/image-1.png)
1. Następnie należy wyszukać "MQTT", wybrać integrację z listy, a w następnym okienku wybrać "MQTT" jeszcze raz.
    ![Home Assistant - settings - add MQTT](/assets/image-2.png)
    ![Home Assistant - settings - add MQTT](/assets/image-3.png)
1. W następnym oknie należy podać adres IP modułu Deimic Master (1), numer portu, jeśli jest inny niż domyślny `1883` (2), oraz potwierdzić opcje (3).
    ![Home Assistant - configure MQTT](/assets/image-5.png)
    > Jeśli w module ustawiono login i hasło do brokera MQTT, należy wpisać je w tym samym oknie. Dane te można sprawdzić w **DEIMIC Configurator**.
1. Po zatwierdzeniu integracja MQTT pojawi się na liście w zakładce "Devices & services". Jeśli Home Assistant zgłasza błąd połączenia, należy sprawdzić, czy adres IP modułu jest poprawny i czy oba urządzenia są w tej samej sieci.

## Krok 2 - instalacja Studio Code Server
Jest to dodatek do Home Assistant, który pozwoli na późniejszą edycję plików konfiguracyjnych bezpośrednio z Home Assistant, z podświetlaniem składni i podpowiedziami YAML.

1. Należy przejść do ustawień (1) i wybrać "Dodatki" (2).
    ![Home Assistant - addons](/assets/image-4.png)
    > W nowszych wersjach Home Assistant sekcja "Dodatki" (Add-ons) może nazywać się "Aplikacje" (Apps). Działa tak samo.
1. W następnym oknie należy kliknąć "Wyszukaj dodatek" w prawym dolnym rogu, następnie wpisać "Studio Code Server" i wybrać z listy.
    ![Home Assistant - add Studio Code Server](/assets/image-6.png)
1. W następnym oknie należy potwierdzić instalację. Po instalacji warto włączyć opcje "Uruchom przy starcie" oraz "Pokaż na pasku bocznym", a następnie kliknąć "Uruchom".
    ![Home Assistant - add Studio Code Server](/assets/image-7.png)
1. Po zainstalowaniu dodatku, po lewej stronie pojawi się nowa ikona, która umożliwi edycję konfiguracji. Plik `configuration.yaml` znajduje się w głównym folderze konfiguracji.
    ![Home Assistant - Studio Code Server yaml preview](/assets/image-8.png)

## Krok 3 - konfiguracja urządzeń
Urządzenia dodaje się edytując konfigurację (plik `configuration.yaml`). Plik ten ma określoną strukturę, którą należy utrzymać – YAML jest wrażliwy na wcięcia (zawsze spacje, nigdy tabulatory).

### Opis słów kluczowych
* `mqtt` - musi znajdować się nad całą konfiguracją urządzeń, oznacza że wszystkie wiersze poniżej dotyczą integracji MQTT (patrz krok 1). W pliku może wystąpić tylko jeden raz.
* `binary_sensor` / `sensor` / `switch` / etc. - typ klasy urządzenia; więcej informacji [w dokumentacji Home Assistant](https://www.home-assistant.io/docs/configuration/customizing-devices/#device-class)
* `unique_id` – unikalny identyfikator każdego urządzenia; można stosować następujący standard nazewnictwa: `<nr seryjny modułu>_<typ gniazda><numer>`, np. "1a2c1953_o00", gdzie "1a2c1953" to nr seryjny mastera. Identyfikator nie może się powtarzać.
* `name` – nazwa, pod jaką urządzenie będzie wyświetlane
* `state_topic` - temat MQTT z aktualnym stanem urządzenia (kończy się na `/get`)
* `command_topic` - temat MQTT, na który Home Assistant wysyła polecenia (kończy się na `/set`)
* `payload_on`, `payload_off` - wartości, które ustawiają dany stan urządzenia: włączony (`ON`) lub wyłączony (`OFF`)
* `state_on`, `state_off` - wartości, które oznaczają odczytany stan urządzenia
* `device_class` – konfiguracja typu urządzenia (ustawienie konkretnego czujnika: wilgotności, temperatury, ruchu) - definiuje sposób działania i wygląd urządzenia w Home Assistant; każda klasa urządzeń ma swoje własne typy - więcej szczegółów w dokumentacji Home Assistant, np. [tutaj](https://www.home-assistant.io/integrations/sensor/#device-class)

### Skąd brać adresy tematów
Do podglądu komunikacji MQTT służy aplikacja **MQTT Explorer**. Należy połączyć się w niej z adresem IP modułu Deimic Master (port `1883`). Za każdym razem, gdy stan urządzenia zmienia się, odpowiedni temat MQTT zmienia się. W ten sposób można dowiedzieć się, jakie tematy należy ustawić w konfiguracji Home Assistant.
![MQTT Explorer deimic example](/assets/image-9.png)

Aplikacja **Deimic Configurator** umożliwia sprawdzenie, do jakiego wyjścia/wejścia podłączone jest dane urządzenie. Wiedząc gdzie szukać, prościej odnaleźć odpowiedni temat w **MQTT Explorer**. Aby sprawdzić daną akcję, rozwiń pole opisu klikając na trójkąt w aplikacji MQTT Explorer.

Praktyczny sposób:
1. Otwórz MQTT Explorer i rozwiń gałąź `system/<nr seryjny Master>`.
1. Włącz światło lub naciśnij przycisk w domu – w MQTT Explorer podświetli się temat, który właśnie się zmienił.
1. Skopiuj ścieżkę tematu i wartość (np. `ON` / `OFF` albo `SHORT:1` / `SHORT:0`) do konfiguracji poniżej.

### Przykładowy kod
Poniższy kod należy dopisać na końcu pliku `configuration.yaml`, zamieniając `1a2c1953` na numer seryjny własnego modułu.

```yaml
mqtt:
  switch:
    - unique_id: "1a2c1953_o00"
      name: "Output 00"
      state_topic: "system/1a2c1953/outputs/0/get"
      command_topic: "system/1a2c1953/outputs/0/set"
      payload_on: "ON"
      payload_off: "OFF"
      state_on: "ON"
      state_off: "OFF"
      optimistic: false
      qos: 0
      retain: true

    - unique_id: "1a2c1953_o01"
      name: "Output 01"
      state_topic: "system/1a2c1953/outputs/1/get"
      command_topic: "system/1a2c1953/outputs/1/set"
      payload_on: "ON"
      payload_off: "OFF"
      state_on: "ON"
      state_off: "OFF"
      optimistic: false
      qos: 0
      retain: true

  sensor:
    - unique_id: "Temp_sensor"
      name: "Temperature"
      state_topic: "system/1a2c1953/analog_smart_inputs/30/0/get"
      unit_of_measurement: "° C"
      device_class: "temperature"

    - unique_id: "Humidity_sensor"
      name: "Humidity"
      state_topic: "system/1a2c1953/analog_smart_inputs/24/3/get"
      unit_of_measurement: "%"
      device_class: "moisture"

  binary_sensor:
    - unique_id: "Motion_sensor"
      name: "Motion sensor"
      state_topic: "system/1a2c1953/smart_inputs/24/2/get"
      payload_on: "SHORT:1"
      payload_off: "SHORT:0"
      device_class: "motion"

    - unique_id: "smart_sensor01"
      name: "Smart sensor 01"
      state_topic: "system/1a2c1953/smart_inputs/22/0/get"
      payload_on: "SHORT:1"
      payload_off: "SHORT:0"

    - unique_id: "smart_sensor02"
      name: "Smart sensor 02"
      state_topic: "system/1a2c1953/smart_inputs/22/1/get"
      payload_on: "SHORT:1"
      payload_off: "SHORT:0"
```

Szablon kolejnego urządzenia – wystarczy skopiować, podać własny numer seryjny Master, numer wejścia oraz nowy, niepowtarzalny `unique_id`:

```yaml
    - unique_id: "smart_sensor03"
      name: "Smart sensor 03"
      state_topic: "system/<nr seryjny Master>/smart_inputs/22/0/get"
      payload_on: "SHORT:1"
      payload_off: "SHORT:0"
```

### Zapisanie i wczytanie konfiguracji
1. Zapisz plik w Studio Code Server (`Ctrl + S`).
1. Przejdź do "Narzędzia deweloperskie" (Developer tools), zakładka "YAML", i kliknij "Sprawdź konfigurację" (Check configuration). Jeśli pojawi się błąd, zwykle chodzi o złe wcięcie lub powtórzony `unique_id`.
1. Gdy sprawdzenie zakończy się powodzeniem, kliknij "Uruchom ponownie" (Restart) albo w tej samej zakładce wybierz przeładowanie "Encje MQTT" (MQTT entities).
1. Nowe urządzenia pojawią się w "Devices & services" → "MQTT" → "Encje". Sprawdź działanie, przełączając wyjście w Home Assistant i obserwując zmianę w domu oraz w MQTT Explorer.

## Krok 4 - HomeKit Bridge (iPhone, aplikacja Dom)
Rozwinięciem instalacji może być integracja [HomeKit Bridge](https://www.home-assistant.io/integrations/homekit/), która udostępnia urządzenia Deimic w aplikacji Dom na iPhonie, iPadzie i Apple Watch oraz pozwala sterować nimi przez Siri.

1. W Home Assistant należy przejść do "Devices & services", kliknąć "Add integration" i wyszukać "HomeKit Bridge".
1. W kreatorze należy wybrać domeny, które mają być widoczne w aplikacji Dom (np. `switch`, `sensor`, `binary_sensor`), i zatwierdzić.
1. Po zakończeniu kreatora w "Powiadomieniach" Home Assistant pojawi się kod QR parowania.
1. Na iPhonie należy otworzyć aplikację Dom, wybrać "Dodaj akcesorium" i zeskanować kod QR. Telefon i Home Assistant muszą być w tej samej sieci Wi-Fi/LAN.
    > Jeśli nie wszystkie urządzenia mają być widoczne w aplikacji Dom, w opcjach integracji HomeKit Bridge można wskazać konkretne encje do włączenia lub wykluczenia.

## Krok 5 - sterowanie przez asystenta AI Grok (serwer MCP)
Home Assistant ma wbudowany serwer MCP (Model Context Protocol). Po jego włączeniu asystent AI Grok może odczytywać stany i sterować urządzeniami Deimic dodanymi w kroku 3.

> Grok łączy się z serwerem MCP z internetu, dlatego Home Assistant musi być dostępny pod publicznym adresem HTTPS, np. przez Home Assistant Cloud (Nabu Casa) albo reverse proxy z certyfikatem. Nie należy wystawiać portu `8123` do internetu bez HTTPS.

1. Należy utworzyć osobne konto tylko dla asystenta: "Ustawienia" → "Osoby" → "Dodaj osobę", np. `mcp-asystent`, z opcją "Zezwalaj na logowanie" i długim, losowym hasłem. Nigdy nie należy podawać asystentowi danych konta właściciela.
1. Należy zalogować się jako `mcp-asystent`, otworzyć profil (nazwa na dole paska bocznego) → zakładka "Bezpieczeństwo" → "Tokeny dostępu o długim okresie ważności" → "Utwórz token". Token należy od razu skopiować i przechowywać jak hasło.
1. Należy włączyć serwer MCP: "Devices & services" → "Add integration" → "Model Context Protocol Server" (w nowszych wersjach także "Ustawienia" → "System" → "AI").
1. Adres serwera ma postać `https://<adres Home Assistant>/api/mcp`. Adres `https://<adres Home Assistant>/api/mcp/assist` daje dostęp wyłącznie do sterowania urządzeniami udostępnionymi asystentowi – zalecany na początek.
1. Należy udostępnić urządzenia Deimic asystentowi: "Ustawienia" → "Asystenci głosowi" → zakładka "Udostępnij" (Expose) i zaznaczyć wybrane encje. Nie należy udostępniać bramy, alarmu ani zamków bez wyraźnej potrzeby.
1. W Groku należy dodać własny serwer MCP: podać adres z punktu 4 i token z punktu 2 jako nagłówek `Authorization: Bearer <token>`. Przykład dla API xAI ([dokumentacja Remote MCP Tools](https://docs.x.ai/developers/tools/remote-mcp)):

    ```json
    {
      "type": "mcp",
      "server_url": "https://<adres Home Assistant>/api/mcp/assist",
      "server_label": "dom",
      "server_description": "Home Assistant z systemem Deimic: światła, przekaźniki i czujniki",
      "authorization": "Bearer <token>"
    }
    ```

1. Należy sprawdzić działanie, prosząc Groka np. „Włącz Output 00” albo „Jaka jest temperatura?”, i obserwując zmianę w Home Assistant oraz w MQTT Explorer.
    > W razie wycieku tokena należy go od razu usunąć w profilu konta `mcp-asystent` i wygenerować nowy.

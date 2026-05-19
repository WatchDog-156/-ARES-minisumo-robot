<div align="center">

# Panel Danych Wizualnych ARES

</div>

Projekt to aplikacja okienkowa stworzona w frameworku Qt, służąca do sterowania robotem klasy Minisumo z jednoczesnym odczytem i wizualizacją danych z czujników. Głównym celem oprogramowania jest wsparcie w implementacji algorytmów sterowania i tworzeniu lepszych strategii w autonomicznych walkach robotów.

<div align="center">

![PDW_ARES](img/ikonka.png)

</div>

## Funkcjonalności

- **Zarządzanie połączeniem**: Ręczne łączenie i rozłączanie z robotem za pomocą interfejsu Bluetooth.
- **Zdalne sterowanie**: Możliwość zadawania predefiniowanych komend ruchowych oraz wysyłania własnych poleceń tekstowych.
- **Wizualizacja robota (ROBOT)**: Interaktywny diagram przedstawiający numeryczne dane z sensorów w czasie rzeczywistym. Czujniki odległości są reprezentowane jako stożki o zmiennej długości i kolorze. Dodatkowo wyświetlana jest aktualna moc i kierunek pracy silników.
- **Wizualizacja ścieżki (ROAD)**: Wyrysowywanie przebytej przez robota drogi na siatce 1x1 m. Ścieżka zmienia kolor w zależności od prędkości, a orientację robota wskazuje wirtualna strzałka.
- **Wykresy w czasie rzeczywistym**:
  - **TOF**: Dynamiczne wykresy danych z czujników odległości (IR) z możliwością wybiórczego ukrywania poszczególnych linii.
  - **LINE DETECTORS**: Dynamiczne wykresy odczytów z czujników białej linii (odbiciowych).
- **Logowanie (LOG)**: Dedykowane okienko do monitorowania logów przesyłanych przez platformę.
- **Wielojęzyczność**: Wsparcie dla zmiany języka interfejsu użytkownika.

## Interfejs Użytkownika

Główne okno aplikacji składa się z:
1. **Paska nawigacyjnego** (góra okna): Przyciski przełączające główne widoki wizualizacji (`ROBOT`, `ROAD`, `TOF`, `LINE DETECTORS`).
2. **Obszaru roboczego** (centrum): Miejsce wyświetlania aktualnie wybranego wykresu lub diagramu.
3. **Panelu kontrolnego** (prawa strona): Przyciski do połączenia Bluetooth (Connected/Disconnected), wybór języka, przyciski kierunkowe sterowania, pole tekstowe na komendy i przycisk do okna logów.

## Protokół Komunikacyjny

Aplikacja łączy się z platformą sprzętową przy wykorzystaniu standardu **Bluetooth Low Energy (BLE)** i profilu **Nordic UART Service (NUS)**.

* **UUID Usługi**: `6E400001-B5A3-F393-E0A9-E50E24DCCA9E`
* **Charakterystyka TX**: `6E400002-B5A3-F393-E0A9-E50E24DCCA9E`
* **Charakterystyka RX**: `6E400003-B5A3-F393-E0A9-E50E24DCCA9E`

### Struktura Ramki Danych
Dane przesyłane są w postaci ciągów znaków ASCII, a poszczególne sekcje oddzielone są spacjami:
```
LINE a a IR b b b b MOTOR c c
```

**Zakresy wartości zmiennych:**
* `a` (czujniki linii): `0` - `4095`
* `b` (czujniki IR): `0` - `800`
* `c` (silniki): `-100` - `100`

Poprawność danych jest gwarantowana dwupoziomowo: w warstwie fizycznej przez sprzętowe sumy kontrolne CRC standardu BLE, a w warstwie aplikacji poprzez programową weryfikację poprawności składni oraz typów odebranych znaków.

---
*Projekt zrealizowany w ramach przedmiotu Wizualizacja Danych Sensorycznych.*
## 🔥 Kalkulator podgrzewania wody

Proste, responsywne narzędzie przeglądarkowe (single-file HTML/CSS/JS) do obliczania energii cieplnej potrzebnej do podgrzania zbiornika wody (zasobnika CWU / bufora), mocy wymaganej do podgrzewania przepływowego oraz szacowanego czasu nagrzewania.

---

## ✨ Główne funkcje

- **Zakres temperatur:** ustawianie temperatury początkowej oraz docelowej wody (`1–99,9 °C`) z automatycznym wyliczeniem przyrostu `ΔT`.
- **Podgrzanie pojemnościowe (zasobnik / bufor):** obliczenie energii netto w **kWh** oraz **MJ** dla zadanej objętości wody (`1–1000 l`).
- **Podgrzanie przepływowe:** wyliczenie wymaganej ciągłej mocy cieplnej w **kW** oraz przepływu godzinowego w **l/h** dla strumienia w **l/min** (`0,1–50 l/min`).
- **Czas podgrzania zasobnika:** oszacowanie czasu grzania (godziny, minuty, sekundy) dla zadanej mocy źródła ciepła (`0,1–50 kW`).
- **Raportowanie do druku / PDF:** pole `TAG:` na notatki obiektowe oraz przycisk **Wydrukuj raport** generujący wydruk A4 z datą i godziną w formacie `RRRR-MM-DD_hh-mm-ss`.
- **Tryb jasny i ciemny:** przełącznik motywu z zapamiętywaniem wyboru w `localStorage`.

---

## ▶️ Szybki start

### Kalkulator w przeglądarce (`index.html`)
Wystarczy otworzyć plik `index.html` dwuklikiem w dowolnej przeglądarce (działa też offline na telefonie i komputerze).

lub link https://woodstock4.github.io/kalkulator-podgrzewania-wody/

---

## 📐 Model matematyczny i wzory

Dla czystej wody o gęstości $\rho \approx 1\ \text{kg/l}$ i cieple właściwym $c_w = 4{,}186\ \text{kJ/(kg}\cdot\text{K)}$:

- **Energia podgrzania zbiornika:**
  $$Q = m \cdot c_w \cdot (T_{\text{końcowa}} - T_{\text{początkowa}})$$
- **Moc podgrzewania przepływowego:**
  $$P = \frac{\dot{V}}{60} \cdot c_w \cdot \Delta T \quad [\text{kW}]$$
- **Czas podgrzania (energia netto):**
  $$t = \frac{Q}{P}$$

## Licencja

Projekt udostępniany na licencji [MIT](LICENSE).

# Tally Forms — Build Spec

Two forms. Build in Tally, share via URL. Free tier sufficient unless photo uploads needed (paid).
Progress bar: enable in form settings → show as percentage (not "3 of 8") → more satisfying movement.

---

## FORM 1 — Formularz: Dane do strony
*Onboarding form. Sent after deposit paid. Multi-step — 8 pages.*

---

### PAGE 1 — Start (12%)
*Cover screen + existing site gate on one page.*

**[STATEMENT]**
> Wypełnienie zajmuje około 5 minut — lub nawet 1 minutę, jeśli masz już stronę.
> Jeśli nie masz gotowych tekstów — napisz hasłowo, my przygotujemy.

---

**[MULTIPLE CHOICE]** "Czy masz już stronę internetową?"
Required: YES
Options:
- Tak
- Nie

**[URL]** "Adres Twojej obecnej strony"
Required: NO
Placeholder: https://
Conditional: show if above = "Tak"

**[CHECKBOXES]** "Co chcesz zachować ze starej strony?"
Required: NO
Conditional: show if existing site = "Tak"
Options:
- Dane kontaktowe (telefon, email, adres)
- Opisy usług
- Bio / opis firmy
- Social media
- Opinie klientów

**[LONG TEXT]** "Co chcesz zmienić lub dodać?"
Required: NO
Placeholder: np. "nowy numer telefonu", "inne usługi", "dodaj WhatsApp"
Conditional: show if existing site = "Tak"

**[STATEMENT]** *(conditional: show if existing site = "Tak")*
> Jeśli zaznaczyłeś wszystko i nie ma zmian — możesz pominąć resztę i kliknąć "Wyślij".

**[URL]** "Profil Google Moja Firma (jeśli masz)"
Required: NO
Placeholder: https://maps.google.com/... lub https://g.page/...
*Opcjonalne — jeśli podasz, automatycznie pobierzemy dane kontaktowe i opinie.*
Conditional: show if existing site = "Nie"

---

### PAGE 3 — Twoje dane (25%)
*Contact info + CTA + communication preference — all operational, one page.*

**[SHORT TEXT]** "Imię i nazwisko lub nazwa firmy"
Required: YES
Placeholder: Jan Kowalski / Salon Urody Kwiatkowski

**[SHORT TEXT]** "Stanowisko / tytuł zawodowy"
Required: YES
Max characters: 40
Placeholder: Doradca finansowy / Kosmetolog / Agent ubezpieczeniowy

**[PHONE]** "Telefon"
Required: YES
Placeholder: +48 123 456 789

**[EMAIL]** "Email"
Required: YES

**[SHORT TEXT]** "Miasto / obszar działania"
Required: YES
Placeholder: Kraków / Kraków i okolice

**[SHORT TEXT]** "Adres firmy (jeśli chcesz mapę na stronie)"
Required: NO
Placeholder: ul. Floriańska 12, 31-021 Kraków
*We generate the map embed — you just provide the address.*

**[MULTIPLE CHOICE]** "Jaki jest główny cel strony — co ma zrobić odwiedzający?"
Required: YES
Options:
- Zadzwonić do mnie
- Napisać na WhatsApp
- Wysłać formularz kontaktowy
- Umówić spotkanie
- Przyjść do lokalu

**[MULTIPLE CHOICE]** "Jak preferujesz kontakt podczas realizacji projektu?"
Required: YES
Options:
- WhatsApp
- Telefon
- Email

**[SHORT TEXT]** "Numer WhatsApp (jeśli inny niż kontaktowy)"
Required: NO
Placeholder: +48 123 456 789
Conditional: show if communication = "WhatsApp"

---

### PAGE 4 — Twoje usługi (37%)

**[STATEMENT]**
> 3 usługi, na których zarabiasz najwięcej.
> Dla każdej odpowiedz: Dla kogo? Jaki problem rozwiązujesz? Jaki efekt dostaje klient?
> Możesz pisać hasłowo — my przygotujemy tekst.

**[SHORT TEXT]** "Usługa 1 — nazwa"
Required: YES
Max characters: 40
Placeholder: Doradztwo kredytowe

**[SHORT TEXT]** "Usługa 1 — dla kogo i efekt"
Required: YES
Max characters: 120
Placeholder: Właściciele firm → kredyt w 2 tygodnie

**[SHORT TEXT]** "Usługa 1 — cena (opcjonalnie)"
Required: NO
Placeholder: od 300 PLN / 150 PLN/h / wycena indywidualna

**[SHORT TEXT]** "Usługa 2 — nazwa"
Required: YES
Max characters: 40

**[SHORT TEXT]** "Usługa 2 — dla kogo i efekt"
Required: YES
Max characters: 120
Placeholder: Osoby prywatne → najlepsza oferta z 20 banków

**[SHORT TEXT]** "Usługa 2 — cena (opcjonalnie)"
Required: NO
Placeholder: od 300 PLN / 150 PLN/h / wycena indywidualna

**[SHORT TEXT]** "Usługa 3 — nazwa"
Required: YES
Max characters: 40

**[SHORT TEXT]** "Usługa 3 — dla kogo i efekt"
Required: YES
Max characters: 120
Placeholder: Freelancerzy → kredyt bez umowy o pracę

**[SHORT TEXT]** "Usługa 3 — cena (opcjonalnie)"
Required: NO
Placeholder: od 300 PLN / 150 PLN/h / wycena indywidualna

---

### PAGE 5 — Dlaczego klienci wybierają właśnie Ciebie? (50%)

**[STATEMENT]**
> 3 konkretne powody. Unikaj ogólników ("jakość", "doświadczenie") — wszyscy to piszą.
> Przykłady: "Jedyna certyfikowana X w mieście" / "Odpowiadam w 2 godziny" / "15 lat tylko w tej branży"

**[SHORT TEXT]** "Powód 1"
Required: YES
Max characters: 120
Placeholder: np. Jedyny certyfikowany doradca X w Krakowie

**[SHORT TEXT]** "Powód 2"
Required: YES
Max characters: 120

**[SHORT TEXT]** "Powód 3"
Required: YES
Max characters: 120

---

### PAGE 5B — Jak pracujesz (opcjonalnie) (56%)
*Process description — skip entirely if not applicable. Tradespeople, craftspeople, consultants benefit most.*

**[STATEMENT]**
> Opcjonalnie — jeśli Twoja praca przebiega według konkretnych etapów, opisz je tutaj.
> Przykład: "1. Ocena noża → 2. Ostrzenie zgrubne → 3. Finiszowanie → 4. Polerowanie → 5. Test"
> Możesz pominąć tę stronę jeśli nie dotyczy.

**[SHORT TEXT]** "Tytuł sekcji (opcjonalnie)"
Required: NO
Placeholder: Jak pracuję / 5 etapów realizacji / Jak wygląda współpraca

**[LONG TEXT]** "Etapy pracy — krok po kroku (opcjonalnie)"
Required: NO
Placeholder: 1. Ocena i wycena\n2. Realizacja\n3. Odbiór i korekty\n4. Wdrożenie
*Napisz po jednym etapie w linii. My dopracujemy opis.*

---

### PAGE 6 — O Tobie i opinie (62%)
*Bio + reviews on one page — both personal, both optional-ish.*

**[LONG TEXT]** "Krótkie bio — opisz w punktach:"
Required: NO
Placeholder: • Od którego roku działasz
• Gdzie pracowałeś wcześniej
• Specjalizacja / nisza
• Dla kogo głównie pracujesz
Jeśli nie masz tekstu — napisz hasłowo, my przygotujemy.

**[SHORT TEXT]** "Od którego roku działasz?"
Required: NO
Placeholder: 2012

**[SHORT TEXT]** "Liczba obsłużonych klientów"
Required: NO
Placeholder: 200+

**[SHORT TEXT]** "Ulubiony cytat lub motto (opcjonalnie)"
Required: NO
Max characters: 150
Placeholder: "Jeśli twój nóż nie tnie — to znaczy, że czas na Pana Mnie." / cytat z książki / własne motto

**[SHORT TEXT]** "Autor cytatu (opcjonalnie)"
Required: NO
Placeholder: Abraham Lincoln / własne

---

**[STATEMENT]**
> Opinie klientów — opcjonalne. Jeśli nie masz, możemy pominąć lub użyć anonimowych przykładów.

**[LONG TEXT]** "Opinia 1 — treść"
Required: NO
Max characters: 200
Placeholder: "Dzięki współpracy zaoszczędziłem 300 zł miesięcznie na kredycie..."

**[SHORT TEXT]** "Opinia 1 — autor"
Required: NO
Max characters: 60
Placeholder: Marek K., właściciel firmy budowlanej

**[LONG TEXT]** "Opinia 2 — treść"
Required: NO
Max characters: 200

**[SHORT TEXT]** "Opinia 2 — autor"
Required: NO
Max characters: 60

---

### PAGE 7 — Linki i materiały (75%)
*Social media + photos + domain — all "assets you hand over".*

**[URL]** "Facebook"
Required: NO
Placeholder: https://facebook.com/twojaprofil

**[URL]** "Instagram"
Required: NO

**[URL]** "LinkedIn"
Required: NO

**[SHORT TEXT]** "WhatsApp — numer do przycisku kontaktowego"
Required: NO
Placeholder: +48 123 456 789

**[MULTIPLE CHOICE]** "Zdjęcie profilowe"
Required: YES
Options:
- Mam własne — przyślę na WhatsApp / email
- Nie mam — użyj stocków pasujących do branży
- Nie mam — użyj AI (generowane)
- Przyślę później (przed wdrożeniem)

**[MULTIPLE CHOICE]** "Logo"
Required: YES
Options:
- Mam — przyślę na WhatsApp / email
- Nie mam — na razie bez logo
- Przyślę później

**[MULTIPLE CHOICE]** "Domena"
Required: YES
Options:
- Mam już domenę
- Nie mam — proszę o pomoc

**[SHORT TEXT]** "Adres domeny"
Required: NO
Placeholder: jankowalski.pl
Conditional: show if domain = "Mam już domenę"

---

### PAGE 8 — Ostatnie pytania (87%)
*Constraints + approver + slug + scope acceptance + consents — all end-of-form housekeeping.*

**[LONG TEXT]** "Czy jest coś czego NIE chcesz na stronie?"
Required: NO
Placeholder: np. żadnych zdjęć stockowych z uśmiechniętymi ludźmi, bez formularzy kontaktowych, bez konkretnego koloru

**[MULTIPLE CHOICE]** "Kto będzie akceptował gotową stronę?"
Required: YES
Options:
- Ja sam/a
- Ja i wspólnik / partner
- Inna osoba (marketing, rodzina)

**[SHORT TEXT]** "Nazwa projektu do URL"
Required: NO
Placeholder: kowalski-ubezpieczenia-krakow
*Format: nazwisko-branża-miasto. Zostaw puste — my zaproponujemy.*

**[STATEMENT]**
> Standardowy czas realizacji: 5–10 dni roboczych od otrzymania wszystkich materiałów.

**[CHECKBOXES — REQUIRED]** "Zakres projektu — akceptacja"
Required: YES
Options (all must be checked):
- Projekt obejmuje jedną rundę poprawek
- Dodatkowe zmiany wyceniane są osobno
- Publikacja następuje po płatności końcowej

**[CHECKBOXES]** "Zgody produkcyjne"
Required: NO
Options:
- Nie mam gotowych tekstów — proszę przygotować na podstawie moich odpowiedzi
- Nie mam zdjęć — użyj stocków / AI pasujących do branży
- Mogę przesłać dodatkowe materiały przed wdrożeniem

**[CHECKBOX]** "Zgoda na portfolio"
Required: NO
Option: Zgadzam się na pokazanie tej strony w portfolio OneViz

---

### THANK YOU PAGE (100%)

> Dziękujemy! Wrócimy do Ciebie w ciągu 24 godzin z potwierdzeniem i harmonogramem.
>
> **Jeden krok:** Proszę przesłać zdjęcie profilowe na WhatsApp: [Twój numer]
> Wystarczy jedno dobre zdjęcie — resztą zajmiemy się my.
>
> Pytania? Napisz na ten sam numer.

---
---

## FORM 2 — Formularz: Zmiana na stronie
*Maintenance update form. Single page. Under 60 seconds.*

---

**[STATEMENT]**
> Powiedz nam co zmienić — wrócimy z potwierdzeniem w ciągu 24–72 godzin.

**[SHORT TEXT]** "Twoje imię i strona"
Required: YES
Placeholder: Jan Kowalski / jankowalski.pl

**[MULTIPLE CHOICE]** "Priorytet"
Required: YES
Options:
- Standard — do 3 dni roboczych
- Pilne — do 24 godzin (+150 PLN)

**[CHECKBOXES]** "Co chcesz zmienić?"
Required: YES
Options:
- Numer telefonu
- Adres email
- Opinia klienta (dodaj / usuń / zmień)
- Opis usługi
- Zdjęcie
- Informacja o urlopie / godziny
- Inne

**[SHORT TEXT]** "Nowy numer telefonu"
Required: NO
Conditional: show if "Numer telefonu" checked

**[SHORT TEXT]** "Nowy adres email"
Required: NO
Conditional: show if "Adres email" checked

**[LONG TEXT]** "Nowa opinia — treść i autor"
Required: NO
Placeholder: "Świetna obsługa!" — Anna K., Kraków
Conditional: show if "Opinia klienta" checked

**[LONG TEXT]** "Zmiana opisu usługi — która i nowy tekst"
Required: NO
Placeholder: Usługa 2: nowy opis...
Conditional: show if "Opis usługi" checked

**[LONG TEXT]** "Treść informacji o urlopie lub zmiana godzin"
Required: NO
Placeholder: Urlop 15–22 lipca, kontakt przez email
Conditional: show if "Informacja o urlopie" checked

**[LONG TEXT]** "Inne zmiany — opisz"
Required: NO
Conditional: show if "Inne" checked

**[SHORT TEXT]** "Termin (opcjonalne)"
Required: NO
Placeholder: przed 15 lipca

---

### THANK YOU PAGE

> Otrzymaliśmy Twoją prośbę. Wrócimy z potwierdzeniem w ciągu 24–72 godzin.
> Pilna sprawa? WhatsApp: [Twój numer]

---

## Tally Setup Notes

- **Progress bar:** enable → show as % not "X of 8" → Settings → Progress bar → Percentage
- **Cover page:** Page 1 (Witaj) should be the form cover screen, not counted in progress
- **Workspace:** "OneViz" — both forms live here
- **Photos:** handled outside Tally (WhatsApp / email) — stays on free plan
- **Notifications:** email alert to yourself on every submission
- **Branding:** logo + accent color in Tally settings
- **Sharing:** Form 1 URL sent after deposit; Form 2 URL sent to all active maintenance clients

---

## Variable Mapping (internal — for template fill)

```
PAGE 3  → FULL_NAME, TITLE, PHONE, EMAIL, CITY, GOOGLE_MAPS_EMBED (generated from address)
          CTA_PRIMARY (from goal choice), preferred contact channel (operational)
PAGE 4  → SERVICE_1_TITLE/DESC/PRICE, SERVICE_2_TITLE/DESC/PRICE, SERVICE_3_TITLE/DESC/PRICE
PAGE 5  → WHY_1_TITLE/DESC, WHY_2_TITLE/DESC, WHY_3_TITLE/DESC
PAGE 5B → PROCESS_TITLE, PROCESS_STEPS
PAGE 6  → BIO_SHORT, BIO_LONG, EXPERIENCE_YEARS (calculated from "since year"),
          CLIENTS_COUNT, PERSONAL_QUOTE, QUOTE_AUTHOR,
          REVIEW_1_TEXT/AUTHOR, REVIEW_2_TEXT/AUTHOR
PAGE 7  → FACEBOOK_URL, INSTAGRAM_URL, LINKEDIN_URL, WHATSAPP_NUMBER, PHOTO_URL
PAGE 2  → if URL provided → run scraper/scrape.js first, then override with form delta
```

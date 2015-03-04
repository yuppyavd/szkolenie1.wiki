# Funkcjonalność aplikacji

1) Dzieci
- listowanie wszystkich dzieci
- listowanie dzieci przypisanych do grupy (klasy)
- możliwość dodawania nowych dzieci
- możliwość przypisywania dzieci do grup (klas)
- lista grup (klas)
- definiowanie nowych grup (klas)

2) Zajęcia
- lista zajęć
- możliwość definiowania nowych zajęć
- możliwość określenia dnia i godziny zajęć (cyklicznie, np. każdy poniedziałek o godzinie 13:00)
- możliwość przypisania, które dziecko chodzi na jakie zajęcia
- listowanie zajęć, które odbywają się w określonym dniu (np. dzisiejszym)
- listowanie dzieci chodzących na dane zajęcia
- określanie, które dziecko było na zajęciach w danym dniu
- listowanie dzieci, które były na zajęciach w danym dniu
- listowanie dzieci, które nie były na zajęciach w danym dniu, a są na nie zapisane

Encje nie muszą posiadać szczegółowych danych np. dziecka czy zajęć, wystarczy nazwa dziecka, nazwa zajęcia, nazwa grupy.
Należy większą wagę zwrócić na pozostałe atrybuty encji, które pozwolą na zrealizowanie pełnej funkcjonalności aplikacji.
Warto zwrócić uwagę na to, że dane historyczne (np. kto był na jakich zajęciach o danej godzinie) powinny zostać zachowane, nawet po zmianie aktualnych danych (np. godziny prowadzenia zajęć, bądź wypisanie dziecka z danych zajęć).
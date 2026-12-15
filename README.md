# Scoundrel po polsku

Scoundrel to pasjans w stylu roguelike: schodzisz przez loch zbudowany ze zwykłej talii kart,
walczysz z potworami, zbierasz broń i mikstury i próbujesz wyjść z tego żywy. Grę wymyślili
**Zach Gage i Kurt Bieg** (2011).

To nieoficjalne omówienie zasad, napisane od nowa własnymi słowami i uzupełnione przykładami
z rozrysowanym stołem. Nie jest powiązane z autorami gry ani przez nich zatwierdzone.

## Czego potrzebujesz

- zwykłej talii 52 kart (jokery nie biorą udziału w grze),
- kartki i ołówka do liczenia życia, chyba że wolisz liczyć w pamięci.

## Przygotowanie

1. Odłóż do pudełka czerwone figury (walety, damy i króle w kierach i karach) oraz oba czerwone asy.
   W grze zostają 44 karty.
2. Potasuj je i połóż zakryte po lewej stronie. Ten stos to **Loch**.
3. Zapisz **20**: tyle masz życia na starcie i nigdy nie możesz mieć więcej.

## Co oznaczają karty

| Kolor | Kart | Czym są | Wartość |
|---|---|---|---|
| ♣ trefl i ♠ pik | 26 | **potwory** | liczba z karty; walet 11, dama 12, król 13, as 14 |
| ♦ karo | 9 | **broń** | 2–10 |
| ♥ kier | 9 | **mikstury** | 2–10 |

## Stół

```
┌──────┐   ┌──────────────────┐   ┌───────────┐
│      │   │                  │   │           │
│ Loch │   │   P O K Ó J      │   │ Odrzucone │
│      │   │  [_] [_] [_] [_] │   │           │
└──────┘   └──────────────────┘   └───────────┘

           ┌──────────────────┐
           │ Wyposażona Broń  │
           ├──────────────────┤
           │ Potwory pokonane │
           │   tą Bronią      │
           └──────────────────┘
```

Zużyte karty odkładasz zakryte na jeden stos. Gdzie on leży, nie ma znaczenia; wygodnie jest
trzymać go na prawo od Pokoju.

## Jak wygląda tura

1. **Odkryj Pokój.** Dobieraj karty z wierzchu Lochu, aż przed tobą leżą cztery odkryte.
   Od drugiej tury jedna z nich zostaje z poprzedniego Pokoju, więc dobierasz trzy.
2. **Wejdź albo uciekaj.** Ucieczka oznacza, że zgarniasz wszystkie cztery karty i wsuwasz je pod spód
   Lochu. Uciekać wolno dowolnie często, ale nigdy z dwóch Pokoi pod rząd.
3. **Rozpatrz trzy karty.** Jeśli wchodzisz, bierzesz po jednej trzy z czterech kart, w kolejności,
   którą sam wybierasz. Czwarta zostaje na stole i otwiera następny Pokój.

## Jak rozpatrzyć kartę

### Broń ♦

Podniesionej broni nie da się schować na później: od razu kładziesz ją odkrytą przed sobą.
Jeśli miałeś już broń, poprzednia trafia na stos zużytych razem ze wszystkimi potworami,
które nią pokonałeś.

### Mikstura ♥

Leczy tyle, ile wynosi jej wartość, ale nigdy ponad 20, a potem odkładasz ją na zużyte.
W jednej turze działa tylko pierwsza mikstura. Każdą kolejną z tej samej tury odrzucasz bez efektu.

### Potwór ♣ ♠

Wybierasz, czym walczysz:

- **Gołymi rękami** tracisz tyle życia, ile wynosi wartość potwora, a kartę odkładasz na zużyte.
- **Bronią** kładziesz potwora na broni (albo na potworach, które już na niej leżą) tak, żeby wartość
  broni było widać. Tracisz tylko różnicę *potwór − broń*. Gdy broń jest silniejsza, nie tracisz nic.

  *Broń 7 przeciw piątce: bez strat. Broń 7 przeciw damie (12): tracisz 5.*

**Broń się tępi.** Kiedy broń pokona potwora, od tej chwili wolno nią walczyć tylko z potworami
**nie silniejszymi** od ostatniego, którego nią pokonałeś. Silniejszego musisz przyjąć gołymi rękami,
ale broń zostaje przy tobie na słabszych przeciwników.

*Broń 4 pokonała króla (13), więc dziewiątkę też pokona, bo 9 ≤ 13. Jeśli jednak najpierw użyjesz jej
na dziewiątce, króla (13) przyjmiesz już gołymi rękami: od tej pory broń sięga tylko potworów do 9.*

## Koniec gry i wynik

Gra kończy się, gdy życie spadnie do zera albo gdy przejdziesz przez cały Loch.

- **Przegrana:** zsumuj wartości potworów, które zostały w Lochu, i odejmij je od zera.
  Wynik jest ujemny.
- **Wygrana:** wynikiem jest życie, które ci zostało. Jeśli masz pełne 20, a ostatnią kartą
  gry była mikstura, doliczasz jeszcze jej wartość.

---

## Przykłady rozgrywki

### Przykład 1: Wejście do pierwszego Pokoju

Odkrywasz 4 karty z Lochu:

```
Zdrowie: 20      Broń: brak

┌──────────┐  ┌──────────┐  ┌──────────┐  ┌──────────┐
│ 7 pik ♠  │  │ 3 karo ♦ │  │ 5 kier ♥ │  │ K tref ♣ │
│          │  │          │  │          │  │          │
│ Potwór   │  │ Broń     │  │ Mikstura │  │ Potwór   │
│    7     │  │    3     │  │    5     │  │   13     │
└──────────┘  └──────────┘  └──────────┘  └──────────┘
 Pokój -- musisz wybrać 3 z 4 kart
```

**Decyzja:** Bierzesz 3 karo ♦ (Broń), 5 kier ♥ (Mikstura) i 7 pik ♠ (Potwór). Zostawiasz K trefl ♣ na następny Pokój.

**Krok 1** - Bierzesz **3 karo ♦ (Broń)** - musisz ją wyposażyć:
```
Zdrowie: 20

┌──────────┐                   ┌──────────┐
│ 7 pik ♠  │   ┌──────────┐    │ K tref ♣ │
│          │   │ 3 karo ♦ │    │          │
│ Potwór   │   │ Broń     │    │ Potwór   │
│    7     │   └──────────┘    │   13     │
└──────────┘  Wyposażona Broń  └──────────┘
```

**Krok 2** - Bierzesz **5 kier ♥ (Mikstura)** - ale masz już 20 HP, więc nic nie dodaje:
```
Zdrowie: 20 (maks!)

┌──────────┐                   ┌──────────┐
│ 7 pik ♠  │   ┌──────────┐    │ K tref ♣ │
│          │   │ 3 karo ♦ │    │          │
│ Potwór   │   │ Broń     │    │ Potwór   │
│    7     │   └──────────┘    │   13     │
└──────────┘  Wyposażona Broń  └──────────┘
```

**Krok 3** - Bierzesz **7 pik ♠ (Potwór)** - walczysz Bronią 3 karo ♦: 7 - 3 = **4 obrażenia**:
```
Zdrowie: 20 - 4 = 16

                       ┌──────────┐
  ┌──────────┐         │ K tref ♣ │
  │ 7 pik ♠  │ <-P     │          │
  │ 3 karo ♦ │ <-B     │ Potwór   │
  └──────────┘         │   13     │
  Wyposażona Broń      └──────────┘
                       Pozostaje
```

---

### Przykład 2: Ograniczenie Broni przy kolejnych Potworach

Masz Broń 5 karo ♦, która pokonała już Potwora 9 pik ♠. Teraz w Pokoju widzisz:

```
Zdrowie: 12

┌──────────┐  ┌──────────┐  ┌──────────┐  ┌──────────┐
│ 4 tref ♣ │  │ D pik ♠  │  │ 7 kier ♥ │  │ 2 pik ♠  │
│          │  │          │  │          │  │          │
│ Potwór   │  │ Potwór   │  │ Mikstura │  │ Potwór   │
│    4     │  │   12     │  │    7     │  │    2     │
└──────────┘  └──────────┘  └──────────┘  └──────────┘

Wyposażona Broń:
┌──────────┐
│ 9 pik ♠  │ <- ostatni pokonany Potwór (wartość 9)
│ 5 karo ♦ │ <- Broń (wartość 5)
└──────────┘
Broń może atakować Potwory o wartości <= 9
```

**4 trefl ♣ (wartość 4):** 4 <= 9, więc **MOŻNA** użyć Broni. Obrażenia: 4 - 5 = 0 (brak obrażeń!)

**D pik ♠ (wartość 12):** 12 > 9, więc **NIE MOŻNA** użyć Broni. Musisz walczyć gołymi rękami: -12 HP!

**2 pik ♠ (wartość 2):** 2 <= 9, więc **MOŻNA** użyć Broni. Obrażenia: 2 - 5 = 0 (brak obrażeń!)

**Najlepsza strategia:** Weź 7 kier ♥ (leczenie +7, do 19), potem walcz Bronią z 4 trefl ♣, a na końcu z 2 pik ♠.
Obie walki są bez obrażeń. D pik ♠ zostaje na następny Pokój.

Kolejność ma znaczenie: gdybyś najpierw pokonał 2 pik ♠, Broń sięgałaby już tylko Potworów do 2,
a 4 trefl ♣ musiałbyś przyjąć gołymi rękami (-4 HP).

```
Po turze:
Zdrowie: 12 + 7 = 19

┌──────────┐
│ 2 pik ♠  │ <- ostatni pokonany Potwór
│ 4 tref ♣ │    (teraz Broń atakuje tylko <= 2!)
│ 9 pik ♠  │
│ 5 karo ♦ │ <- Broń
└──────────┘

┌──────────┐
│ D pik ♠  │ <- pozostaje na następny Pokój
└──────────┘
```

---

### Przykład 3: Unikanie Pokoju

Odkrywasz Pokój pełen silnych Potworów:

```
Zdrowie: 8       Broń: brak

┌──────────┐  ┌──────────┐  ┌──────────┐  ┌──────────┐
│ A pik ♠  │  │ K tref ♣ │  │ D pik ♠  │  │ 2 kier ♥ │
│          │  │          │  │          │  │          │
│ Potwór   │  │ Potwór   │  │ Potwór   │  │ Mikstura │
│   14     │  │   13     │  │   12     │  │    2     │
└──────────┘  └──────────┘  └──────────┘  └──────────┘
Trzy potężne Potwory! Bez Broni to śmierć!
```

**Decyzja:** Unikasz Pokoju! Zbierasz wszystkie 4 karty i kładziesz je na spodzie Lochu.

```
┌─────────┐
│  Loch   │ <- A pik ♠, K tref ♣, D pik ♠, 2 kier ♥
│  .....  │    trafiają na spód
│  .....  │
└─────────┘

UWAGA: Następnego Pokoju NIE MOŻESZ uniknąć!
```

---

### Przykład 4: Punktacja - przegrana

Twoje zdrowie spada do 0. W Lochu pozostało jeszcze 5 kart:

```
Zdrowie: 0    KONIEC GRY!

Pozostałe karty w Lochu:
┌──────────┐ ┌──────────┐ ┌──────────┐ ┌──────────┐ ┌──────────┐
│ 8 tref ♣ │ │ 3 kier ♥ │ │ W pik ♠  │ │ 4 karo ♦ │ │ 6 pik ♠  │
│          │ │          │ │          │ │          │ │          │
│ Potwór   │ │ Mikstura │ │ Potwór   │ │ Broń     │ │ Potwór   │
│    8     │ │          │ │   11     │ │          │ │    6     │
└──────────┘ └──────────┘ └──────────┘ └──────────┘ └──────────┘

Potwory w Lochu: 8 tref ♣ (8) + W pik ♠ (11) + 6 pik ♠ (6) = 25
Wynik: 0 - 25 = -25
```

---

## Autorzy i źródło

Scoundrel zaprojektowali **Zach Gage i Kurt Bieg** w 2011 roku i bezpłatnie udostępnili
oryginalne zasady po angielsku (strona Zacha Gage'a: [stfj.net](http://stfj.net)). Nazwa gry
i oryginalny tekst zasad należą do autorów.

Ten opis to nieoficjalne, fanowskie omówienie: zasady są tu streszczone własnymi słowami,
a przykłady z rozrysowanym stołem są nowe. Repozytorium nie jest powiązane z autorami gry
ani przez nich zatwierdzone.

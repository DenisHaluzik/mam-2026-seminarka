# MAM 2026 – seminární práce (3D tiskárna, LP model)

Podklady k seminární práci z Manažerského modelování (ZČU, cvičení ÚT 13:00).

## Soubory

| soubor | co to je |
|---|---|
| `MAM_2026_Prijmeni.xlsx` | hotový model – vyřešený Řešitelem (Simplex LP), včetně listu **Výsledková sestava 1**. Nastavení Řešitele je ve wookbooku uložené, takže po otevření stačí Data → Řešitel → Řešit. |
| `MAM_2026_chat.pdf` | přepis přípravy – odvození modelu, výsledek a postup v Řešiteli krok za krokem |

## Model

Proměnné:

- `x1` = počet držáků na mobil [ks]
- `x2` = počet dekoračních přívěšků [ks]
- `x3` = počet dokoupených balení filamentu (1 balení = 0,5 kg) [ks]

Účelová funkce:

```
z = 200*x1 + 120*x2 - 300*x3  ->  MAX
```

Omezující podmínky:

```
  2*x1 +    1*x2             <= 144     (čas tisku, 6 dní)
 35*x1 +   25*x2 - 500*x3    <= 300     (materiál v gramech)
0,18*x1 + 0,05*x2            <=  15     (energie v kWh)
  1*x1 +    1*x2             <= 100     (skladovací prostor)
```

Obligatorní podmínky: `x1, x2, x3 >= 0`

## Výsledek

| | hodnota |
|---|---|
| x1 (držáky) | 44 |
| x2 (přívěšky) | 56 |
| x3 (balení filamentu) | 5,28 |
| **zisk z** | **13 936 Kč** |

List `Model` obsahuje vyřešené hodnoty, list `Výsledková sestava 1` je výstup Řešitele.

Vázaná omezení jsou čas (144 h) a skladovací prostor (100 ks), materiál vychází přesně.
Energie zůstává nevyužitá – spotřeba 10,72 kWh z 15 kWh.

## Postup v Excelu

1. Data → Řešitel
2. Nastavit cíl `$E$6`, na **Max**, změnou buněk `$B$4:$D$4`
3. Omezení: `$E$10:$E$13` ≤ `$G$10:$G$13`
4. Zaškrtnout nezáporná čísla, metoda **Simplex LP**
5. Řešit → v okně výsledků vybrat zprávu **Výsledky** (Výsledková listina)
6. Uložit jako `MAM_2026_<příjmení>.xlsx`

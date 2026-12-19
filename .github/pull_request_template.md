## Co i dlaczego

Closes #

## Checklista

- [ ] Kazdy nowy endpoint ma `@RequirePermission` i test "bez uprawnienia -> 403"
- [ ] Kwoty jako `NUMERIC` / `decimal.js`, nigdy `number`
- [ ] Zapytania filtrowane po `company_id` (RLS)
- [ ] Zatwierdzone dokumenty nie sa modyfikowane (tylko korekty)
- [ ] Migracja przetestowana w gore i w dol (jesli dotyczy)
- [ ] Zmiana kontraktu API jest wsteczna kompatybilna (oasdiff zielony)
- [ ] Testy dla kazdego kryterium akceptacji
- [ ] Tlumaczenia pl / ro / en (jesli dotyczy UI)

## Obszar krytyczny?

- [ ] Tak: magazyn, pieniadze, faktury/KSeF, uprawnienia lub migracje. Wymagana recenzja czlowieka.
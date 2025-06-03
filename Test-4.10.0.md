# Test af release 4.10.0

Se [Test af _Deltag Aarhus (test)_](Test) for generelle oplysninger om hvordan du logger ind i _Deltag Aarhus
(test)_.

[Changelog](https://github.com/itk-dev/deltag.aarhus.dk/blob/release/4.10.0/CHANGELOG.md#4100---2025-04-22)

## Nye features

### Visning af borgerforslag med antal støtter

En borgerforslagsredaktør kan se et overblik over alle borgerforslag med antal støtter på
<https://stgdeltag.srvitkstgweb02.itkdev.dk/admin/citizen-proposal>. Visningen er tilgængelig som menupunkt på
indholdsoversigten:

![Borgerforslagsoverblik](images/4.10.0/citizen-proposal-overview.png)

#### Hvad skal testes?

* Test at borgerforslagslisten viser det den skal, dvs. alle borgerforslag og deet korrekte antal støtter.
* Test at eksport af data virker.
* Test at der logges ved besøg på sider angivet i `/admin/config/audit_log`

### Fremhævning af indhold

En redaktør kan oprette indholdssektioner på oversigtssider, som peger på andet indhold, til brug som inspiration til brugere.

![Screenshot 2025-06-03 at 10 53 44](https://github.com/user-attachments/assets/dc2e4d3a-7b30-40f0-b9bf-a4d64ecfcffe)


#### Hvad skal testes?

* Test at sektionen kan oprettes
* Test at visningen af den oprettede sektion bliver vist som forventet.

### Visning af en liste med Seneste Projekter/Høringer/Borgerforslag/Begivenheder/Statiske sider

En redaktør kan oprette indholdssektioner på oversigtssider, som viser en liste med Seneste Projekter/Høringer/Borgerforslag/Begivenheder/Statiske sider

![Screenshot 2025-06-03 at 10 58 03](https://github.com/user-attachments/assets/c00a9dbe-435d-4919-b369-50d26b690476)

#### Hvad skal testes?

* Test at sektionen indholdsliste kan oprettes
* Test at Seneste kan vælges som indholdsliste
* Test at visningen af den oprettede sektion bliver vist som forventet.

### Liste element for Projekter/Høringer/Borgerforslag/Begivenheder/Statiske sider

Der er en opdateret visning af Projekt/Høring/Borgerforslag/Begivenhed/Statiske side elementer i lister.

![Screenshot 2025-06-03 at 11 00 06](https://github.com/user-attachments/assets/a0d0ea9b-ec41-4390-b0b9-a4502ae5b554)

#### Hvad skal testes?

* Test at liste elementerne viser korrekt indhold

### Links på baggrundsbillede (Hero)

Der er en ny visning til brug som Hero på oversigtssider.

![Screenshot 2025-06-03 at 10 54 33](https://github.com/user-attachments/assets/b2b512d1-72c7-4c56-bbb5-4fbe2b2ca934)

#### Hvad skal testes?

* Test at sektionen "Links on a background" kan oprettes
* Test at visningen af den oprettede sektion bliver vist som forventet. 


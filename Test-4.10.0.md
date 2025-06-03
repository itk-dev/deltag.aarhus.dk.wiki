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

#### Hvad skal testes?

* Test at sektionen kan oprettes
* Test at visningen af den oprettede sektion bliver vist som forventet.

### Visning af en liste med Projekter/Høringer/Borgerforslag/Begivenheder/Statiske sider

En redaktør kan oprette indholdssektioner på oversigtssider, som viser en liste med Projekter/Høringer/Borgerforslag/Begivenheder/Statiske sider

#### Hvad skal testes?

* Test at sektionen kan oprettes
* Test at visningen af den oprettede sektion bliver vist som forventet.

### Liste element for Projekter/Høringer/Borgerforslag/Begivenheder/Statiske sider

Der er en opdateret visning af Projekt/Høring/Borgerforslag/Begivenhed/Statiske side elementer i lister.

#### Hvad skal testes?

* Test at liste elementerne viser korrekt indhold



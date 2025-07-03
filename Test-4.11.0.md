# Test af release 4.11.0

Se [Test af _Deltag Aarhus (test)_](Test) for generelle oplysninger om hvordan du logger ind i _Deltag Aarhus
(test)_.

[Changelog](https://github.com/itk-dev/deltag.aarhus.dk/blob/release/4.11.0/CHANGELOG.md#4110---2025-07-01)

## Nye features

### Flere datoer på pretix-begivenheder

En begivenhedsredaktør kan nu oprette flere tider¹ på en begivenhed.

Alle tider for en begivenhed vises i en liste på en begivenhed og det er muligt at tilmelde sig de enkelte tider, se fx
<https://stgdeltag.srvitkstgweb02.itkdev.dk/public_meeting/155>. Hver tid har sin egen url så man nemt kan henvise til
en bestemt tid, fx <https://stgdeltag.srvitkstgweb02.itkdev.dk/public_meeting/155/1>.

> [!NOTE]
> Bemærk at der mangler danske oversættelser hist og her.

#### Hvad skal testes?

* Test at begivenhedsredaktør kan oprette mere end én tid på en begivenhed.
* Test at alle tider vises.
* Test at man kan tilmelde sig en bestemt tid.

¹: Begrebet "en tid“ bruges her i samme betydning som i en frisørtid, dvs. "en tid“ dækker over både sted, dato, start-
   og slutklokkeslet og alt det andet.

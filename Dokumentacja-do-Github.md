### Branches:
1. **Master**: Branch główny na którym znajduje się stabilna wersja aplikacji. Moduły na tej gałęzi są aktualizowane po pewnym czasie spędzonym na gałęzi Release Candidate.
   
2. **Release Candidate**: Branch zawierajacy aplikacje z funkcjami gotowymi do pusha na master, ale wymagają ostatnich testów i poprawek.
   
3. **Testing**: Służąca do testowania funkcji, które zostały wprowadzone lub zmienione. Jest to miejsce, w którym programiści mogą wdrażać nowe funkcje i testować je przed zatwierdzeniem do głównego brancha (RC).
   
4. **69-nazwa-issue**: branche stworzone zgodnie z nazwami konkretnych issue lub funkcji. Utworzone przez zakładke issues lub features.

5. **Release** - branch zawierający wersję aplikacji gotową do produkcji. Kod na tej gałęzi jest przygotowany do wdrożenia. Wersja aplikacji na tej gałęzi jest co jakiś czas pobierana z gałęzi Master, po odpowiednich przygotowaniach do produkcji.

### Nazewnictwo Pull Requestów (PRs):
[testing] <--- [69-nazwa-issue]

![gh drawio](https://github.com/JakubKonkol/MixIT/assets/91895624/eb160421-bfd9-4c7b-8f47-8c3b27c758d4)

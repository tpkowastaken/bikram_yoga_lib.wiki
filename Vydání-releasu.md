# Jak vydat release na pub.dev:

1. Změnit verzi v [pubspec.yaml](https://github.com/tpkowastaken/bikram_yoga_lib/blob/main/pubspec.yaml#L3)

2. Přidat vstup do [changelog.md](https://github.com/tpkowastaken/bikram_yoga_lib/blob/main/CHANGELOG.md) pro novou verzi

3. Zkontrolovat, zda proběhly poslední testy na [githubu](https://github.com/tpkowastaken/bikram_yoga_lib/actions)

4. Vytvořit [nový release](https://github.com/tpkowastaken/bikram_yoga_lib/releases/new)

5. Vložit změny v changelog.md do popisku releasu

6. Jako tag zvolit v.x.x.x - kdy místo x jsou čísla verze v pubspec.yaml

7. publish release👍

# Neúspěch splnit tyto instrukce bude znamenat chybu při nahrávání na pub.dev
- chybovou hlášku můžete najít na [github actions](https://github.com/tpkowastaken/bikram_yoga_lib/actions/workflows/pub-publish.yml)

# IV Olimpiada Sztucznej Inteligencji / 4th Polish AI Olympiad
<p align="center">
  <img src="logo_oai.png" alt="LogoIVOAI" width="30%">
</p>

Witamy w repozytorium z zadaniami IV Olimpiady Sztucznej Inteligencji. Olimpiada jest skierowana do uczniów szkół średnich i podstawowych z całej Polski, którzy interesują się sztuczną inteligencją. Celem jest zwiększenie zainteresowania AI i wyłonienie składów reprezentacji na zawody międzynarodowe.

## Informacje ogólne
**Strona główna:** [Olimpiada Sztucznej Inteligencji](https://www.oai.edu.pl/o-olimpiadzie)

Czwarta edycja Olimpiady odbędzie się w trzech etapach:
- Pierwszy etap, online, 01.12.2026 - 25.01.2027. 
- Drugi etap, regionalny, w Krakowie, Poznaniu, Warszawie i Wrocławiu, 05 - 07.03.2027 
- Trzeci etap, finał, w Krakowie, 23 - 26.04.2027. 

Regulamin i sylabus są dostępne na naszej stronie:
- [Regulamin](https://www.oai.edu.pl/dokumenty/regulamin),
- [Sylabus](https://www.oai.edu.pl/dokumenty/syllabus/).

Oficjalny kanał komunikacji z uczestnikami to platforma Discord. Dostęp do niej otrzymują uczestnicy po dokonaniu rejestracji.

## Zadania
W ramach pierwszego etapu Olimpiady uczestnicy zmierzą się z następującymi wyzwaniami:

1. **Nie wierz napisom!** – badanie odporności modelu CLIP na mylące napisy umieszczone na obrazach,
2. **Polisemia** – przewidywanie liczby znaczeń słów na podstawie ich zanurzeń,
3. **Miks pod lupą** – rozpoznawanie rodzin instrumentów w nagraniach audio,
4. **Zdążyć na pociąg** – wyznaczanie strategii jazdy w sieci dróg o losowych czasach przejazdu,
5. **Łańcuchy pokarmowe** – przewidywanie relacji drapieżnik–ofiara w sieciach powiązań między gatunkami.

Uwaga: Kolejność zadań została ustalona tak, aby ich trudność stopniowo rosła. Pamiętaj jednak, że odbiór poziomu trudności jest kwestią indywidualną. Jeśli napotkasz trudności przy konkretnym zadaniu, spróbuj zmierzyć się z zadaniem o wyższym numerze — może okazać się dla Ciebie łatwiejsze.

## Sposób oddawania zadań
Uczestnicy będą rozwiązywać zadania samodzielnie i przesyłać je do Komitetu Merytorycznego za pomocą Platformy Konkursowej. Dostęp do niej jest udostępniany uczestnikom po rejestracji. Każde zadanie będzie wymagało przesłania pliku Jupyter Notebook z rozwiązaniem. Wszystkie prace będą oceniane automatycznie na Platformie Konkursowej.

## Środowisko
Lista dozwolonych bibliotek znajduje się w treści każdego zadania, w sekcji „Ograniczenia”, i może się różnić między zadaniami. Można przygotować jedno wspólne środowisko z pliku [`environment.yml`](Etap%20I/environment.yml) lub osobne z plików w folderach zadań. Obecność biblioteki we wspólnym środowisku nie oznacza, że można jej użyć w każdym zadaniu. Rozwiązania były testowane przy użyciu Pythona 3.13. Na potrzeby pracy nad zadaniami, zalecamy wykorzystanie środowiska online [Google Colab](https://colab.google/) lub stworzenie środowiska lokalnego z wykorzystaniem [Anacondy](https://docs.anaconda.com/) (instrukcję instalacji środowiska z pliku YML znajdziesz [tutaj](https://docs.conda.io/projects/conda/en/latest/user-guide/tasks/manage-environments.html#creating-an-environment-from-an-environment-yml-file)).

Notebooki z przyciskiem ![Open In Colab](https://colab.research.google.com/assets/colab-badge.svg) można otworzyć bezpośrednio w Google Colab. Przycisk znajduje się na początku notebooka. Aby zachować swoje zmiany, wybierz w Colabie „Plik” -> „Zapisz kopię na Dysku”.

> Uwaga: To samo rozwiązanie uruchomione w środowisku lokalnym lub Google Colab może zwracać inne wyniki niż na Platformie Konkursowej. Ostateczna ocena Twojego zadania zostanie wyliczona na Platformie Konkursowej.

## Kryteria oceny
Oceny za zadania zostaną wyliczone na podstawie podanych w treściach zadań kryteriów. Za każde zadanie w pierwszym etapie uczestnicy mogą zdobyć maksymalnie 100 punktów.

## Licencje
Repozytorium korzysta z następujących zasobów objętych licencjami:
- Zbiór danych [`Microsoft COCO 2017`](https://cocodataset.org/) użyty w zadaniu `Nie wierz napisom!`, adnotacje na licencji [CC BY 4.0](https://creativecommons.org/licenses/by/4.0/). Wybrane fotografie są w metadanych COCO oznaczone licencją [CC BY 2.0](https://creativecommons.org/licenses/by/2.0/); obowiązują również [warunki użytkowania COCO](https://cocodataset.org/#termsofuse). Część fotografii została zmodyfikowana przez organizatorów poprzez naniesienie syntetycznych napisów.
```
Tsung-Yi Lin, Michael Maire, Serge Belongie, James Hays, Pietro Perona, Deva Ramanan, Piotr Dollár, and C. Lawrence Zitnick. ECCV 2014. Microsoft COCO: Common Objects in Context.
```
- Model [`CLIP ViT-B/32`](https://huggingface.co/openai/clip-vit-base-patch32) (OpenAI) użyty w zadaniu `Nie wierz napisom!`, oficjalna implementacja na licencji [MIT](https://github.com/openai/CLIP/blob/main/LICENSE)
```
Alec Radford et al. ICML 2021. Learning Transferable Visual Models From Natural Language Supervision.
```
- Model [`ResNet-50`](https://docs.pytorch.org/vision/stable/models/generated/torchvision.models.resnet50.html) użyty w zadaniu `Nie wierz napisom!`, implementacja z biblioteki Torchvision, wagi `IMAGENET1K_V2` wytrenowane na zbiorze ImageNet-1K
```
Kaiming He, Xiangyu Zhang, Shaoqing Ren, and Jian Sun. CVPR 2016. Deep Residual Learning for Image Recognition.
```
- Wektory słów `GloVe` (`glove.2024.wikigiga.300d`, Stanford NLP) użyte w zadaniu `Polisemia`, licencja [PDDL v1.0](https://opendatacommons.org/licenses/pddl/1-0/)
- Słownik `WordNet 3.0` (Princeton University) użyty w zadaniu `Polisemia`, [licencja WordNet 3.0](https://wordnet.princeton.edu/license-and-commercial-use)
- Zbiór danych `NSynth` użyty w zadaniu `Miks pod lupą`, licencja [CC BY 4.0](https://creativecommons.org/licenses/by/4.0/)
```
Jesse Engel, Cinjon Resnick, Adam Roberts, Sander Dieleman, Mohammad Norouzi, Douglas Eck, and Karen Simonyan. ICML 2017. Neural Audio Synthesis of Musical Notes with WaveNet Autoencoders.
```
- Sieć dróg użyta w zadaniu `Zdążyć na pociąg` powstała na podstawie danych `OpenStreetMap` © autorzy OpenStreetMap, licencja [ODbL 1.0](https://opendatacommons.org/licenses/odbl/1-0/)
- **Treści zadań** (opisy, materiały dydaktyczne) - udostępnione na licencji [CC BY-NC-SA 4.0](https://creativecommons.org/licenses/by-nc-sa/4.0/). Licencja ta nie obejmuje zasobów wymienionych powyżej, które pozostają na swoich własnych licencjach.

## Kontakt
W razie pytań lub wątpliwości, prosimy o kontakt przez platformę Discord lub e-mail: [oai@oai.edu.pl](mailto:oai@oai.edu.pl) albo wiadomości bezpośrednio na Platformie Konkursowej (można ustawić, aby były widoczne tylko dla Komitetu Merytorycznego tzw. wiadomości prywatne).

Życzymy powodzenia w rozwiązywaniu zadań!

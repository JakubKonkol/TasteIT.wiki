### Branches:

1. **Master**: Branch główny na którym znajduje się stabilna wersja aplikacji. Moduły na tej gałęzi są aktualizowane po pewnym czasie spędzonym na gałęzi Release Candidate.
   
2. **Release Candidate**: Branch zawierajacy aplikacje z funkcjami gotowymi do pusha na master, ale wymagają ostatnich testów i poprawek.
   
3. **Testing**: Służąca do testowania funkcji, które zostały wprowadzone lub zmienione. Jest to miejsce, w którym będziemy testować nowe funkcje przed zatwierdzeniem do brancha RC.
   
4. **69-nazwa-issue**: branche stworzone zgodnie z nazwami konkretnych issue lub funkcji. Utworzone przez zakładke issues lub features.

5. **Release** - branch zawierający wersję aplikacji gotową do produkcji. Kod na tej gałęzi jest przygotowany do deployu. Wersja aplikacji na tym branchu jest co jakiś czas pobierana z gałęzi Master, po odpowiednich przygotowaniach do produkcji.

### Proces tworzenia Branchy, wystawiania oraz oceniania Pull Requests:
1. Klikasz w danego taska i wybierasz "Create a branch", to przygotuje ci już jego nazwę i wystarczy kliknąć "Create Branch" (jeżeli nazwa wydaje ci się zbyt długa, możesz ją trochę skrócić). Swojego brancha tworzysz 'odbijając' się od _Release-Candidate_

![image](https://github.com/user-attachments/assets/f70ee0b6-1ae9-43fd-8d0d-6c7ea731c380)

![image](https://github.com/user-attachments/assets/b951d095-3353-4e4e-9d4f-65c75120f999)

2. Jeżeli podczas pracy na danym branchu chcesz wykonać **commit**, utwórz do niego wiadomość o następującej strukturze: "[69-nazwa-brancha] zajebista funkcja dodana"

3. Jeżeli uważasz, że task jest skończony wykonaj ostateczny commit, **po którym warto pobrać najnowsze zmiany z brancha macierzystego _Release-Candidate_ wykonując następujące komendy:**

`git fetch origin`

`git merge origin/release-candidate`

Jeżeli pojawiły się jakieś konflikty, spróbuj je rozwiązać, ewentualnie konsultując się z kimś z zespołu.
Jeżeli już je rozwiązałeś, wykonaj:

`git add .`

`git commit`

Jeżeli nie było konfiktów, albo je rozwiązałeś i wykonałeś 2 powyższe komendy, wykonaj:

`git push origin 69-nazwa-brancha`

4. Po wypchnięciu zmian na zdalne repozytorium, utwórz 2 Pull Requests (na przykład za pomocą przycisku _Compare and Pull Request_:

a) Na Branch Release-Candidate: Nadaj mu tytuł _[RC] <--- [69-nazwa-brancha]_
   - Po prawej stronie masz sekcje _Reviewers_, kliknij koło zębate, aby oznaczyć wszystkich członków zespołu
   - Masz też sekcję _Assignees_, kliknij _assing yourself_
   - Kliknij _Create Pull Request_ 
   - Sprawdź, czy wszystkie zmiany, które zawiera Pull Request powinny tam być, jeżeli tak, kliknij _Ready for review_ (czy jakoś tak)

![image](https://github.com/user-attachments/assets/6c82cec2-b37c-444e-8597-a61a7eade1e7)

b) Na Branch testing: Nadaj mu tytuł _[testing] <--- [69-nazwa-brancha]_
   - Powtórz kroki z wyżej, CHYBA ŻE NIE pojawia ci się _Able to merge_, wtedy:
   - utwórz nowy branch o nazwie _helping/testing_69-nazwa-brancha_ odbijając się od brancha _69-nazwa-brancha_
   - wystaw PR od _helping/testing_69-nazwa-brancha_ do _testing_, wykonaj kroki z podpunktu a) i rozwiąż konflikty na GitHubie, lub w swoim IDE
   - jeżeli udało ci się rozwiązać konflikty i wszystko się zgadza kliknij _Ready for review_ (czy jakoś tak)

5. Po wystawieniu PRs możesz powiadomić o tym resztę zespołu i poczekać aż ktoś zrecenzuje twoje zmiany 

6. Klikamy _Squash and Merge_ **TYLKO JEŻELI** ktoś da naszej PR, status Approve (robi się to w prawym górnym rogu przyciskiem `Review Changes`)

7. **Po dostaniu Approve, MERGUJESZ PRkę DO TESTING**, gdzie będziemy testować nową funkcjonalność w środowisku testowym, dopiero jak dostanie ona zielone światło tam, będzie można zmergować PRkę do Release-Candidate

8. Jeżeli sprawdzasz PRkę i chcesz poprosić o zmiany w kodzie to masz w `Review Changes` możliwość zaznaczenia fragmentu kodu, który nam się nie podoba i dodać opis, wtedy nie dajemy już _Approve_ tylko _Request Changes_, czy jakoś tak

9. **ZMIANY ZGŁASZAMY NA PR DO RELEASE CANDIDATE**, po to, że jeżeli ktoś ma otwarty branch helping, to po wprowadzeniu zmian po prostu zaciąga je z głównego brancha taska

10. Jeżeli twoja PRka wymaga zmian, wprowadzasz je commitujesz i pushujesz, jeżeli masz otwartą PRkę typu helping musisz zaciągnąć do niej zmiany głównego brancha taska, po przesłaniu zmian, PRki same się zaktualizują.

11. Jeżeli Twoja PRka obali testy na testing, wprowadzasz zmiany na głównym branchu taska, po skończeniu tworzysz nowy branding typu helping i wystawiasz z niego PR do testing.

12. Jeżeli zmienia się status twojego zadania, np. zostało zmergowane do _testing_ PAMIĘTAJ, ŻEBY ZMIENIAĆ TEŻ JEGO STATUS NA TABLICY Z TASKAMI


![gh drawio](https://github.com/JakubKonkol/MixIT/assets/91895624/eb160421-bfd9-4c7b-8f47-8c3b27c758d4)

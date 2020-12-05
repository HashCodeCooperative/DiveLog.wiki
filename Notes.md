GET:

/api/users/{userId}/dives
listowanie nurkowan zalogowanego uzytkownika

/api/users/{userId}/statistics
return ilosci nurkowan, najglebszym nurkowaniu, czas trwania najdluzszego nurkowania

/api/UserDives/{userDiveId}
return: szczegoly danego nurkowania

przeszukiwanie nurkowan usera po podanych parametrach (do wyboru)

/api/divesites
listowanie wszystkich siteow

/api/dives
listowanie wszystkich dostepnych nurkowan


POST:

/api/users/{userId}/dives
dodawanie nowego nurkowania

/api/sites
dodawanie nowego sitea

/api/users
dodawanie usera - rejestracja

dodawanie nurkowania do uzytkownika lub raczej dopisanie uzytkownika do danego nurkowania

DELETE:

/api/dives/{diveId}
usuwanie nurkowania (usuwa nurkowanie ogolne i nurkowanie usera, nie usuwa usera i divesitea)

/api/users/{userId}
usuwanie usera (usuwa usera i info indywidualne nurkowania, nie usuwa siteow i ogolnych nurkowan jezeli sa przypisane do innych uzytkownikow)


Według funkcjonalności:
	1. Rejestracja użytkownika:
	• wypełnienie pól użytkownika za wyjątkiem: UserId, isRegistered, UserDives;
	• System zapisuje użytkownika do bazy danych: POST: /api/Users;

	2. Logowanie użytkownika:
	• Użytkownik wprowadza login/email oraz hasło;
	• System wyszukuje w bazie danych usera z wprowadzonym loginem i sprawdza czy przypisane hasło jest poprawne;
	• Następuje autentykacja i autoryzacja;

	3. Panel użytkownika:
	• System wyświetla: login użytkownika, lista (numery id, nazwy lub opisy) nurkowań użytkownika, statystyki (ilość nurkowań, największa głębokość, czas trwania najdłuższego logowania);

	4. Detale nurkowania:
	- Po kliknięciu na konkretne "nurkowanie" system wyświetla: dane nurkowania z userdive, dane nurkowania z dive (w tym także diveSite oraz users - inni nurkowie biorący udział w danym nurkowaniu);

	5. Dołączanie do nurkowania innych użytkowników*:

	6. Tworzenie nowego nurkowania:
	- Po kliknięciu "plusa" w panelu użytkownika, przechodzimy do panelu dodawania nowego nurkowania;
	- Uzupełniamy pola dotyczące: nurkowania (dane ogólne oraz indywidualne - userDive);
	- Dodajemy diveSite - wybieramy z listy, jeżeli nie ma interesującego nas miejsca na liście możemy utworzyć diveSite klikając ikonę przy liście (przechodzi do nowego panelu w nowej funkcjonalności, być może pop-up);
	- Dodajemy userów, którzy uczestniczyli w tym nurkowaniu (system musi odróżnić userów zarejestrowanych oraz takich których wymienimy tylko z imienia i nazwiska lub nickName);
	- Po kliknięciu "dodaj" wszystkie obiekty zapisywane są do bazy dancyh;

	7. Dodawanie DiveSite:
	- Po przejściu do pop-upu (z panelu tworzenia nurkowań) lub po wybraniu opcji "dodaj miejsce" w panelu użytkownika, przechodzimy do panelu tworzenia DiveSite;
	- Po wprowadzeniu wymaganych rubryk i kliknięciu "dodaj", site jest zapisywany do bazy danych;

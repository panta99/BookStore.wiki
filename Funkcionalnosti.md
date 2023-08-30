# Opšte funkcionalnosti projekta
* Autorizacija upotrebom JWT-a
* Autorizacija na nivou slučaja korišćenja / uloge  
* Upload fajla za jedan entitet  
* Optimalan dizajn baze podataka i code first pristup
* Ispravno vraćanje statusnih kodova uz HTTP response  
* Swagger specifikacija svakog endpointa sa opisom i statusnim kodovima  
* Arhitektura - u skladu sa principima dobre prakse  
* Detaljna serverska validacija svakog endpointa koji menja stanje sistema  
* Paginacija i pretraga 
# Funkcionalnosti po kontrolerima
***
## AuthController
* Generisanje JWT tokena za korisnika
* Brisanje tokena korisnika  
## AuthorController
* Pretraga autora
* Dodavanje autora
* Update autora
* Delete autora
## BookController
* Pretraga i dohvatanje svih knjiga i paginacija
* Dohvatanje odredjene knjige sa svim detaljima
* Dodavanje knjige
* Update knjige
* Dodavanje kolicine knjige na lageru
* Brisanje knjige
## CartController
* Dohvatanje korpe
* Dodavanje knjige u korpu
* Update kolicine knjige u korpi
* Brisanje knjige iz korpe
## CoverController
* Dohvatanje vrste korica
* Dodavanje vrste korica
* Update vrste korica
* Brisanje vrste korica
## GenreController
* Dohvatanje zanrova
* Dodavanje zanrova
* Update zanra
* Brisanje zanra
## LogController
* Pretraga loga
## OrderController
* Dohvatanje porudzbina korisnika
* Kreiranje porudzbine
* Update statusa porudzbine
* Brisanje porudzbine
## PublisherController
* Dohvatanje izdavaca
* Dodavanje izdavaca
* Update izdavaca
* Brisanje izdavaca
## RoleUseCaseController
* Dodavanje RoleUseCase
* Brisanje RoleUseCase
## UserController
* Pretraga korisnika i paginacija rezultata
* Dohvatanje odredjenog korisnika
* Registracija korisnika
* Update korisnika
* Deaktivacija korisnika
* Aktivacija korisnika
* Brisanje korisnika
## YearPublishedController
* Dohvatanje godina objavljivanja
* Dodavanje godine objavljivanja


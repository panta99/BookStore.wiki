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
* Dohvatanje svih knjiga
* Dohvatanje odredjene knjige sa svim detaljima
* Dodavanje knjige
* Update knjige
* Dodavanje kolicine knjige na lageru
* Brisanje knjige
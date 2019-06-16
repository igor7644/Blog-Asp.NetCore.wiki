## **Blog - ASP Project**

Projekat je zamišljen u vidu Bloga. Blog ima svoje korisnike, korisnici mogu da kreiraju postove i da komentarišu postove. Svaki post pripada kategoriji.

Domenski deo aplikacije ima sve entitete. DataAccess deo sadrži migracije i konfiguracije preko kojih se kreirala baza.

Odrađen API za sve entitete (uključujući swagger specifikaciju) i Web CRUD za dva entiteta (User i Post).

Napravljen interfejs za slanje mail-a i napravljena implementacija tog interfejsa gde je definisano kako šaljemo e-mail ako koristimo smtp. E-mail se šalje kada korisnik uspešno kreira post.

### Dijagram:

![Diagram](https://github.com/igor7644/Blog-Asp.NetCore/blob/master/Diagram.png)
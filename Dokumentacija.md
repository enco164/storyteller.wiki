# **Storyteller**
Grupni studentski projekat (Master studije)   
Aplikacija za praćenje dečijih narativa  
[Matematički Fakultet, Univerzitet u Beogradu](http://www.matf.bg.ac.rs/)  

**Studenti:**
+ [Uroš Milenković](https://rs.linkedin.com/in/uroš-milenković-948aab83)
+ Milan Stojković
+ [Nikola Sojčić](https://rs.linkedin.com/in/nikola-sojcic-445922109)
+ [Nikola Grujić](https://rs.linkedin.com/in/nikola-grujic-735a7284)
+ [Darko Stošić](https://rs.linkedin.com/in/darko-stosic-a4497684)

**Predmet:** Programiranje za Web  
**Školska godina:** 2015/2016  
**Profesor:** [Dr. Saša Malkov](http://poincare.matf.bg.ac.rs/~smalkov/)  
**Asistent:** [Anđelka Zečević](http://poincare.matf.bg.ac.rs/~andjelkaz/)  
**Datum:** 25.06.2016  
**Lista zadataka:** [PVEB 15/16 - aplikacija za pracenje narativa](https://docs.google.com/document/d/1ZX7BNEXeGIIOtYmMuoHwA-_7f3lIjfLg9aXEh9eyRho/edit)  

# Uvod
Aplikacija Storyteller je osmišljena sa ciljem da olakša praćenje razvoja dečijih narativa objedinjavanjem više alata i tehnika u jednu celinu.
Aplikacija treba da omogući jednostavan i intuitivan pregled dece i svih detalja vezanih za njihove narative tokom odrastanja.
U daljem radu će detaljnije biti opisan sam proces korišćenja aplikacije.
## Korišćeni alati
1. Korisnički sloj
    - HTML
    - CSS Material Design
    - Angular JS
2. Srednji sloj
    - Apache HTTP Server
    - PHP Laravel framework
3. Sloj podataka
    - MySQL
4. Praćenje verzija
    - Git

## Uputstvo za instalaciju
1. Pokrenuti git, uneti komandu: **git clone https://github.com/enco164/storyteller.git**
2. Neophodno instalirati alate **composer** i **node js**
3. Razvojno okruženje **PHP Storm**
4. Izvršiti sledeće komande u PHP Storm terminalu:
    - **composer install**
    - **cd public**
    - **bower install**
5. Instaliranje baze podataka: **php artisan migrate**
6. Pokretanje aplikacije: **php artisan serve**
7. Pristupanje aplikaciji na adresi: **http://localhost:8000/**

# Opis arhitekture sistema
## Backend
Apache HTTP Server je izabran zbog njegove podrške za PHP modul, i ranijim iskustvom u radu sa njim.

Laravel, PHP framework, je izabran zbog pojednostavljenog povezivanja sa bazom podataka kao i dodatnih olakšica koje pruža pri manipulaciji iste. Laravel sadrži Eloquent komponentu, koju koristi pri migraciji sheme baze iz izvornog koda u relacionu bazu podataka. Poseduje REST kontrolere koji razdvajaju logiku upravljanja resursima od korisničkog interfejsa. Laravelov upravljački interfejs koji se koristi u komandnoj liniji, Artisan CLI omogućava lako i jednostavno izvršavanje migracija i ostalih operacija

## Frontend
Upravljanje korisničkog interfejsa i tokom dijaloga rešeno je upotrebom Angular 1.5.3.

U svrhu stilizovanja aplikacije izabran Material Design framework. 

## Sistem upravljanja bazom podataka (SUBP)
MySQL sistem za upravljanje bazom podataka  je izabran zato što ne zavisi od platforme na kojoj se aplikacija koristi i zato što je to sistem koji se u praksi koristi prilikom razvoja aplikacija za web.

# Opis i organizacija izvornog koda
## Backend
Folder app sadrži sve klase za rad backend-a.  
Klase koje definišu entitete se nalaze u korenu app foldera.  
Klase koje upravljaju transformisanjem atributa se nalaze u folderu Transformers.  
Klase koje upravljaju komunikacijom sa SUBP-om nazivaju se kontroleri i nalaze se u folderu Http/Controllers. Takođe, u istom folder-u se nalazi dokument koji definiše rute.  
Autorizacija i autentikacija se obavljaju preko klasa koje se nalaze u Http/Middleware folderu.  

## Frontend
Folder public sadrži sve klase za rad frontend-a.  
Definisane su klase koje imaju ulogu kontrolera, upravljača rutama i za registrovanje servisa.  
Definisane su html stranice sa glavnom i modalnom formom.  
Neophodno je registrovanje modula u datoteci **app.module.js** kao i u **index.html**.  

## Sistem upravljanja bazom podataka (SUBP)
Dijagram baze podataka kao i sql kod za formiranje baze nalaze se u folderu DB_MODEL.  
Za izmene na dijagramu baze podataka neophodan je **MySQL Workbench**.



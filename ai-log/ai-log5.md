Jurnal utilizare AI - Laborator 5 (Backend cu Express și MariaDB)

Proiect: City Explorer

1. Conflict de port la pornirea containerului MariaDB

Problema întâmpinată: La pornirea containerului MariaDB din directorul `server/` cu `docker compose up -d`, am primit eroarea `Bind for 0.0.0.0:3306 failed: port is already allocated`, deoarece portul 3306 era deja ocupat de un alt serviciu de pe calculator.

Soluția oferită de AI: AI-ul a identificat conflictul de port și m-a ghidat să mut maparea containerului pe portul 3307 (`"3307:3306"` în `server/docker-compose.yml` și `DB_PORT=3307` în `server/.env`), conform secțiunii de probleme frecvente din lucrare. După modificare, containerul `mariadb-tw` a pornit `healthy`.

2. Integrarea noului API Express cu interfața React și middleware-ul de jurnal

Problema întâmpinată: Interfața din Laboratorul 4 folosea încă portul 3002 (`json-server`) și varianta veche a componentei `PanouStatistici.jsx`, iar la implementarea jurnalului de cereri era necesară ordinea corectă a middleware-urilor pentru a prinde și cererile `OPTIONS` de verificare prealabilă.

Soluția oferită de AI: AI-ul m-a ajutat să configurez structura backend-ului în `app/server/` (`db.js`, `index.js`, `jurnal.js`, `rute/jurnal.js`, `rute/statistici.js`), să mut `app.use(jurnal)` înainte de `app.use(cors())`, să validez datele la `POST /api/destinatii` și `PATCH /api/destinatii/:id` și să actualizez `src/api/destinatii.js` și `PanouStatistici.jsx` către `http://localhost:3000/api`.

3. Mesajul „Cannot GET /” la deschiderea http://localhost:3000/

Problema întâmpinată: După pornirea serverului Express, când am deschis `http://localhost:3000/` în browser, a apărut pagina albă cu textul `Cannot GET /`, și nu eram sigur dacă serverul funcționează corect sau ce ar trebui să văd în aplicație.

Prompt utilizat: „asta imi apare cand incerc sa deschid localhost:3000” / „ce ar trebui sa apara in interfata web”

Soluția oferită de AI: Mi-a explicat că portul `3000` servește doar rutele API (`/api/destinatii`, `/api/statistici`, `/api/jurnal/raport`), iar interfața React trebuie deschisă pe portul `5173` (`http://localhost:5173/`). Am verificat apoi aplicația în browser și am confirmat afișarea celor 6 destinații din MariaDB și a panoului de statistici.

4. Rularea interogărilor SQL și a lui EXPLAIN fără DataGrip (pentru capturile din fișă)

Problema întâmpinată: Pentru punctele 5 și 6 din fișa de laborator trebuia să vizualizez tabela `jurnal` după reîncărcarea paginii și cele două planuri de execuție `EXPLAIN` (înainte și după `CREATE INDEX idx_oras`), dar nu aveam DataGrip instalat pe calculator.

Soluția oferită de AI: Mi-a arătat că pot rula interogările SQL direct din terminal prin clientul MariaDB din container (`docker exec mariadb-tw mariadb -t -u web -pweb city_explorer -e "..."`). Astfel am rulat verificările din terminal, am realizat capturile de ecran pentru fișa de laborator (`Laborator5_Badea_Radu-Andrei_632AB.docx`) și am verificat rezultatele `EXPLAIN` (`ALL / NULL / 199840` fără index vs. `ref / idx_oras / 1` cu index).

# gestione-prenotazioni-2info-26-27

## Avvio del progetto

Servono Docker Compose, Node.js e npm. Dalla cartella del progetto:

1. Se non hai già un file `.env`, copia `.env.example` in `.env` e imposta le password.
2. Avvia il database: `docker compose up -d db`.
3. Installa le dipendenze Node.js (solo la prima volta): `npm install`.
4. Avvia il server Express: `npm start`.

Apri [http://localhost:3000](http://localhost:3000) per visualizzare la pagina. Il server resta attivo nel terminale: per fermarlo premi `Ctrl+C`.

## Database MySQL

Il database usa MySQL 8.4 e conserva i dati nel volume persistente `mysql_data`. Verifica che il container sia attivo con `docker compose ps`.

È raggiungibile dalla macchina locale su `127.0.0.1:3306` (o sulla porta configurata in `MYSQL_PORT`). Da altri servizi nello stesso Compose, usa l'host `db` e la porta `3306`. Le credenziali e il nome del database sono configurabili nel file `.env`.

Per arrestare il database senza eliminare i dati, usa `docker compose down`.

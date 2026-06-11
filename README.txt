FG World Cup AI AUTO

Questa versione aggiunge l'automatismo:
- Tab "Auto"
- Tasto "Aggiorna automatico"
- Backend Node/Express
- Scraping server-side con fetch + Playwright
- Fallback manuale corretto

IMPORTANTE:
Questa versione NON può essere caricata come sito statico puro su GitHub Pages/Netlify static.
Serve hosting Node.js, ad esempio:
- Render
- Railway
- Fly.io
- VPS
- oppure PC locale con npm start

Uso locale:
1. Installa Node.js
2. Apri la cartella nel terminale
3. npm install
4. npm start
5. Apri http://localhost:3000

Uso da telefono:
- Pubblica su Render/Railway
- Apri il link dal telefono
- Vai nella tab Auto
- Incolla URL SofaScore/Diretta
- Premi Aggiorna automatico

Nota:
SofaScore/Diretta possono bloccare scraping o cambiare struttura.
Il sistema è sperimentale: controlla sempre i nomi importati.

MY3D LAB - PROTOTIPO 0.2

CONTENUTO
- index.html: applicazione web 3D
- manifest.webmanifest: metadati PWA
- sw.js: cache di base per la shell dell'app

AVVIO
Aprire index.html con un browser moderno. Per l'installazione PWA su iPhone è necessario pubblicare questi file su un hosting HTTPS; Safari -> Condividi -> Aggiungi alla schermata Home.

FUNZIONI
- Forme base, testo 3D
- Selezione multipla, unione e sottrazione (richiede rete per caricare la libreria CSG)
- Misure, posizioni e rotazione
- Salvataggio locale nel browser e progetto JSON trasferibile
- Esportazione STL e 3MF (3MF usa JSZip caricato da CDN)

NOTE IMPORTANTI
Questo è un prototipo, non un CAD certificato. Verificare sempre mesh, scala, orientamento, pareti minime e supporti in Bambu Studio prima di stampare. Le funzioni 3D caricano Three.js da CDN e quindi richiedono connessione Internet al primo avvio. Il salvataggio locale resta nel browser e non sincronizza automaticamente dispositivi.

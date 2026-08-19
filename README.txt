# Rote Bete Karlsruhe – Website-Paket

Dieser Ordner enthält die fertige Website für **Rote Bete Karlsruhe** als statische HTML-Seiten. Das Unternehmen kann diese Dateien direkt auf einem beliebigen Webhost hochladen und mit seiner eigenen Domain verbinden.

## Enthaltene Seiten

- `index.html` – Startseite mit Hero, Philosophie, Highlights und Catering-Teaser
- `speisekarte/index.html` – Komplette Speisekarte (Vorspeisen, Wraps, Bowls, Orientalische Teller)
- `catering/index.html` – Catering-Menüs (Fingerfood bis Buffet Platin)
- `kontakt/index.html` – Adresse, Kontaktdaten, Öffnungszeiten und Karte

## Voraussetzungen

- Ein Webhosting-Paket (z. B. bei Netlify, Vercel, All-Inkl, Strato, DomainFactory, etc.)
- Eine eigene Domain (z. B. `rotebete-karlsruhe.de`)
- FTP-Zugang oder Drag-and-Drop-Upload des Hosters

## Hochladen der Website

1. Entpacken Sie das ZIP-Paket auf Ihrem Computer.
2. Verbinden Sie sich mit dem Webhosting per FTP oder öffnen Sie den Dateimanager des Hosters.
3. Laden Sie **den gesamten Inhalt** dieses Ordners (`index.html`, `speisekarte/`, `catering/`, `kontakt/`, `assets/`, `favicon.ico`, `robots.txt`) in das **Stammverzeichnis (Document-Root)** Ihrer Domain hoch.
   - Bei vielen Hostern heißt dieses Verzeichnis `htdocs`, `html`, `public_html` oder `www`.
4. Warten Sie, bis der Upload abgeschlossen ist.
5. Rufen Sie die Domain im Browser auf.

## Domain verbinden

- Wenn Sie die Domain bereits beim Hoster registriert haben, ist die Website nach dem Upload in der Regel sofort erreichbar.
- Wenn die Domain bei einem anderen Anbieter registriert ist, müssen Sie die **Nameserver** des Webhosters in der Domain-Verwaltung eintragen (der Hoster gibt Ihnen dafür zwei Nameserver wie `ns1.hoster.de` / `ns2.hoster.de`).
- Alternativ können Sie auch A-Records auf die IP-Adresse des Webhosters setzen.

## Anpassungen vornehmen

Die Inhalte (Texte, Preise, Öffnungszeiten, Telefonnummer, E-Mail) sind direkt in den vier HTML-Dateien enthalten. Sie können sie mit einem einfachen Texteditor oder einem HTML-Editor öffnen und bearbeiten. Für größere Änderungen am Design empfehlen wir, sich an die Webdesignerin/den Webdesigner zu wenden, die/die diese Website erstellt haben.

## Technische Hinweise

- Die Website ist rein statisch (HTML/CSS/Bilder) und benötigt kein PHP, keine Datenbank und kein Content-Management-System.
- Die Karte auf der Kontaktseite lädt von OpenStreetMap (Leaflet) und ist ohne eigenen API-Schlüssel nutzbar.
- Die Bilder im Ordner `assets/` sind zur Verwendung auf dieser Website lizenziert.

## Kontakt für technische Fragen

Für Rückfragen zur Bedienung oder zum Hosting wenden Sie sich bitte an die Person, die Ihnen dieses Paket übergeben hat.

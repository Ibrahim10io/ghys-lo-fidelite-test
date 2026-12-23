# Ghys & Lo — Carte fidélité (TEST)

Test public uniquement, pas en production, restaurant non contacté.
Page : https://ibrahim10io.github.io/ghys-lo-fidelite-test/
QR comptoir : https://ibrahim10io.github.io/ghys-lo-fidelite-test/#creer

Parcours client : scan QR comptoir -> crée sa carte (nom + téléphone) -> bouton
Google Wallet (Android/Samsung) / Apple Wallet directement sur la carte.
Vrai pass : Google exige un compte émetteur gratuit (Issuer ID, mode démo puis
publication validée) et un lien signé par un compte de service ; Apple exige un
.pkpass signé avec un certificat Pass Type ID (Apple Developer payant ou
plateforme). Les URLs signées se branchent dans WALLET dans index.html.
En attendant, ajout à l'écran d'accueil (PWA) immédiat.

Relance 4 semaines : vraie notification système dans le rideau du téléphone
(Notification API + service worker sw.js, après autorisation). L'envoi
automatique à tous les clients demandera un backend (push) en production.

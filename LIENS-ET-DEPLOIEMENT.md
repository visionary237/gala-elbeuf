# Gala d'Elbeuf · liens balisés et mise en ligne

Remplacer `{DOMAINE-THREEKINGSTARS}` par le domaine réel une fois confirmé.

| Canal | URL |
|---|---|
| Meta Ads · création affiche (habitants) | `https://{DOMAINE-THREEKINGSTARS}/gala-elbeuf/?utm_source=meta&utm_medium=paid_social&utm_campaign=gala_elbeuf_2026&utm_content=affiche` |
| Meta Ads · création film (sport et inclusion) | `https://{DOMAINE-THREEKINGSTARS}/gala-elbeuf/?utm_source=meta&utm_medium=paid_social&utm_campaign=gala_elbeuf_2026&utm_content=film#pierre-mickael` |
| Meta Ads · création rappel | `https://{DOMAINE-THREEKINGSTARS}/gala-elbeuf/?utm_source=meta&utm_medium=paid_social&utm_campaign=gala_elbeuf_2026&utm_content=rappel` |
| Facebook organique · programme (fans, licenciés) | `https://{DOMAINE-THREEKINGSTARS}/gala-elbeuf/?utm_source=facebook&utm_medium=organic_social&utm_campaign=gala_elbeuf_2026&utm_content=programme#programme` |
| Facebook organique · horaires (parents) | `https://{DOMAINE-THREEKINGSTARS}/gala-elbeuf/?utm_source=facebook&utm_medium=organic_social&utm_campaign=gala_elbeuf_2026&utm_content=horaires#boxe-educative` |
| Facebook organique · portraits (proches du club) | `https://{DOMAINE-THREEKINGSTARS}/gala-elbeuf/?utm_source=facebook&utm_medium=organic_social&utm_campaign=gala_elbeuf_2026&utm_content=portraits#boxeurs` |
| Facebook organique · film (relais associatifs) | `https://{DOMAINE-THREEKINGSTARS}/gala-elbeuf/?utm_source=facebook&utm_medium=organic_social&utm_campaign=gala_elbeuf_2026&utm_content=film#pierre-mickael` |
| Clubs de boxe (messages, groupes) | `https://{DOMAINE-THREEKINGSTARS}/gala-elbeuf/?utm_source=clubs&utm_medium=referral&utm_campaign=gala_elbeuf_2026&utm_content=relais_club#programme` |
| Relais associatifs handicap/inclusion | `https://{DOMAINE-THREEKINGSTARS}/gala-elbeuf/?utm_source=associations&utm_medium=referral&utm_campaign=gala_elbeuf_2026&utm_content=relais_asso#pierre-mickael` |
| QR code affiche papier | `https://{DOMAINE-THREEKINGSTARS}/gala-elbeuf/?utm_source=qr&utm_medium=print&utm_campaign=gala_elbeuf_2026&utm_content=affiche` |

## Mise en ligne

1. Copier le dossier `gala-elbeuf/` (index.html + assets/) à la racine du site ThreeKingStars, pour servir `/gala-elbeuf/`.
2. Dans `index.html`, bloc CONFIGURATION : renseigner `BILLETTERIE_URL`, `VENDEUR`, `PRESTATAIRE`, puis `PRIX_TOTAL_CONSTATE = 15` seulement si le checkout affiche 15 € TTC tout compris.
3. Renseigner `META_PIXEL_ID` pour mesurer les visites (PageView) et les clics billetterie (InitiateCheckout + événement `clic_billetterie`). Aucun événement Purchase n'est envoyé par la page.
4. Les ventes payées se lisent dans le back-office du prestataire de billetterie (export des commandes), pas sur la page.
5. Remplacer `og:image` par une URL absolue une fois le domaine connu.

## Mesure

- Visite : PageView Meta + `visite_page` (dataLayer)
- Clic billetterie : `InitiateCheckout` + `clic_billetterie` avec l'emplacement du bouton
- Billet payé : uniquement via le rapport du prestataire

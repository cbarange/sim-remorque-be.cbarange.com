# Simulateur plateau permis BE

Simulateur 3D gratuit pour s'entraîner à l'exercice de maniabilité de l'épreuve hors circulation (« plateau ») du permis BE : marche arrière avec remorque entre les piquets, puis arrêt de précision.

- Plateau réglementaire de 100 m × 7 m et fiches de maniabilité BE n° 1 à 4 (annexes 2 et 3 de l'arrêté du 10 janvier 2013 modifiant l'arrêté du 23 avril 2012, Journal officiel du 18 janvier 2013).
- Vue conducteur avec rétroviseurs, vue de dessus, mini-carte.
- Voiture aux cotes d'un BMW X2, remorques fourgon tandem, plateau et courte.
- Modes Entraînement, Examen blanc et Démo (le simulateur fait le parcours).
- Éditeur de tracé pour reproduire la fiche de son centre d'examen.

## Contenu

| Fichier | Rôle |
| --- | --- |
| `index.html` | Toute l'application : interface, physique, règles d'examen, rendu 3D |
| `vendor/three.min.js` | three.js r128 (licence MIT), servi localement |
| `netlify.toml` | Configuration Netlify : pas de build, en-têtes de sécurité et de cache |
| `v2/` | Seconde proposition, servie sur `/v2/` : version construite (Vite) d'un autre simulateur, à comparer avec la première |

Aucun back-end : tout tourne dans le navigateur. Les réglages et le tracé personnalisé sont gardés dans le navigateur (localStorage).

## Seconde proposition (`/v2/`)

Le dossier `v2/` contient une seconde version du simulateur, publiée telle quelle sur `https://sim-remorque-be.cbarange.com/v2/`. La racine du site reste la première proposition.

- Vue conducteur immersive (habitacle, grands rétroviseurs, volant 3D), boîte automatique et pédale de frein dosable, remorque à double essieu, voiture aux cotes d'un BMW X2 F39.
- Fichiers construits par Vite avec la base `/v2/` : ne pas les modifier à la main, les régénérer depuis le projet source (`npx vite build --base /v2/`).
- Aucun réglage Netlify supplémentaire : les en-têtes de `netlify.toml` (dont la CSP) s'appliquent et sont compatibles.
- Poids au premier chargement : ≈ 4,6 Mo (textures et ciel HDR compris).

## Lancer en local

```sh
python3 -m http.server 8080
# puis ouvrir http://localhost:8080
```

## Déployer sur Netlify

1. Netlify › Add new site › Import an existing project › GitHub › ce dépôt.
2. Branch to deploy : `main`. Build command : vide. Publish directory : `.` (déjà réglé dans `netlify.toml`).
3. Deploy. Chaque push sur `main` redéploie le site.

### Domaine `sim-remorque-be.cbarange.com`

1. Netlify › Domain management › Add a domain › `sim-remorque-be.cbarange.com`.
2. Chez le gestionnaire DNS de `cbarange.com`, créer un enregistrement `CNAME` : `sim-remorque-be` → `<nom-du-site>.netlify.app`.
3. Netlify fournit le certificat HTTPS automatiquement (Let's Encrypt). Le HTTPS est aussi indispensable au futur volant par inclinaison du téléphone.

## Avertissement

Outil d'entraînement indépendant, sans lien avec l'administration. Certaines positions restent estimées (piquets posés sur les repères de rive, piquet de l'entonnoir, position latérale du point B) : vérifiez avec votre moniteur.

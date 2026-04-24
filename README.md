# pso-2026-ch

Plateforme collaborative pour la formation **Support informatique — PSO 2026 CH**.
Tout le monde se connecte sur la même adresse web et retrouve le même "bureau" : MySQL (local + base partagée), Linux en VM dans le navigateur, dossier de fichiers synchronisés en direct, chat avec **messages texte + vocaux** visible en bas de l'écran.

Déployable gratuitement sur le **cloud** (Render.com) pour que tout le monde y accède depuis chez soi, sans avoir à être sur le même Wi-Fi.

---

## ⚡ TL;DR

**Option A — Cloud (recommandé, tout le monde y accède de partout)**

1. Pousse le dossier `pso-2026-ch/` sur GitHub.
2. Crée un compte sur https://render.com (gratuit, pas de carte).
3. New + → **Blueprint** → connecte ton repo → Apply.
4. Partage l'URL `https://pso-2026-ch.onrender.com` à tes camarades.

**Option B — Local (sur un seul PC du LAN)**

```bash
npm install
npm start           # ou : ./start.sh / start.bat
```

Comptes par défaut : `soufiane`, `prof`, `eleve1`…`eleve12`, mot de passe `pso2026`.

---

## 1. Déployer sur Render.com (gratuit)

### 1.1 Mettre le projet sur GitHub

```bash
cd pso-2026-ch
git init
git add .
git commit -m "initial"
# Crée un repo sur github.com/soufiane/pso-2026-ch (vide, pas de README)
git remote add origin https://github.com/<TON_PSEUDO>/pso-2026-ch.git
git branch -M main
git push -u origin main
```

### 1.2 Créer le service Render

1. Va sur https://dashboard.render.com
2. Clique **New +** → **Blueprint**
3. Connecte ton compte GitHub et choisis le repo `pso-2026-ch`
4. Render détecte `render.yaml` et propose la création du service
5. Clique **Apply** → Render construit et démarre le serveur (~2 min)
6. Une fois "Live", l'URL apparaît : `https://pso-2026-ch.onrender.com` (ou équivalent)

### 1.3 (optionnel) Activer la base MySQL partagée

Render n'a plus de MySQL gratuit en 2026, donc utilise un hébergeur MySQL externe (voir section 3). Puis dans **Environment** du service Render, ajoute la variable :

```
MYSQL_URL = mysql://user:pass@host:port/basename
```

(ou alternativement `MYSQL_HOST`, `MYSQL_USER`, `MYSQL_PASSWORD`, `MYSQL_DATABASE` séparément).

Sans ces variables, la fenêtre "MySQL Partagé" du bureau affiche simplement un message d'indisponibilité — le reste de la plateforme fonctionne normalement.

### 1.4 Partager avec la classe

Envoie l'URL Render à tes camarades. Chacun se connecte avec son identifiant (`eleve1`…`eleve12`) et le mot de passe `pso2026`. Plus besoin d'être sur le même réseau.

### ⚠ Limites du plan gratuit Render

| Limite | Impact pour la classe |
|---|---|
| Sleep après 15 min d'inactivité | Premier accès du jour = 30s de lag pour réveiller le serveur |
| 750h/mois de runtime gratuit | Largement assez si l'app dort la nuit |
| Système de fichiers **éphémère** | Les fichiers partagés et les audios peuvent disparaître à chaque redéploiement. Pour persister, utilise un stockage externe (voir section 4). |
| Logs limités à 30 jours | OK pour une formation |

---

## 2. Lancer en local (dev ou LAN de classe)

```bash
npm install
cp .env.example .env
npm start
```

Sortie :

```
──────────────────────────────────────────────
  Mode          : développement (local)
  Accès local   : http://localhost:3000
  Accès LAN     : http://192.168.1.42:3000
──────────────────────────────────────────────
```

Les camarades sur le même Wi-Fi vont sur `http://192.168.1.42:3000`.
Pense à autoriser le port dans le pare-feu :

- **Windows** : accepter la pop-up au premier `npm start`, ou :
  ```
  netsh advfirewall firewall add rule name="PSO-2026-CH" dir=in action=allow protocol=TCP localport=3000
  ```
- **macOS** : Réglages Système → Réseau → Pare-feu → autorise Node.
- **Linux** : `sudo ufw allow 3000/tcp`

---

## 3. MySQL partagé — hébergeurs gratuits

Render n'inclut plus de MySQL gratuit. Voici les options 2026 sans carte bancaire :

| Hébergeur | Capacité | Remarques |
|---|---|---|
| **Filess.io** | 10 Mo MySQL/PostgreSQL | Inscription email, gratuit à vie. Parfait pour apprendre SQL. |
| **Clever Cloud** | 256 Mo MySQL "DEV" | Compte gratuit, une base DEV par utilisateur. |
| **Railway** | MySQL dans le projet | Crédit gratuit de 5$/mois — suffit si l'activité est modérée. |
| **Aiven** | MySQL 1 mois trial | Ensuite payant, utile pour un trimestre. |

### Exemple : Filess.io

1. https://filess.io → Sign Up
2. Crée une base MySQL → note `host`, `port`, `database`, `username`, `password`.
3. Sur Render → service `pso-2026-ch` → onglet **Environment** → ajoute :
   ```
   MYSQL_HOST     = xxxxx.filess.io
   MYSQL_PORT     = 3307
   MYSQL_USER     = pso2026_xxxxx
   MYSQL_PASSWORD = xxxxxxxx
   MYSQL_DATABASE = pso2026_xxxxx
   ```
4. Clique **Save** → Render redémarre → la pastille MySQL passe 🟢 en haut du bureau.
5. Charge les données d'exemple :
   ```bash
   mysql -h xxxxx.filess.io -P 3307 -u pso2026_xxxxx -p pso2026_xxxxx < scripts/seed.sql
   ```

---

## 4. Persistance des fichiers et audios (optionnel)

Le plan gratuit Render a un **système de fichiers éphémère** : à chaque redéploiement, le dossier `data/` est réinitialisé. Pour une classe qui utilise l'app épisodiquement, c'est généralement acceptable. Si tu veux de la persistance durable :

**A. Plan payant Render ($7/mois)** — ajoute un *persistent disk* monté sur `/var/data` puis dans `render.yaml` :
```yaml
disk:
  name: data
  mountPath: /var/data
  sizeGB: 1
envVars:
  - key: DATA_DIR
    value: /var/data
```

**B. Utiliser Fly.io** (plan gratuit avec 3 Go persistant) — voir fly.io/docs.

**C. Garder sur Render gratuit** et rappeler à la classe d'exporter les fichiers importants avant redéploiement.

---

## 5. Fonctionnalités du bureau

| App | Description |
|---|---|
| 🗄️ **MySQL Local** | Sandbox SQLite dans ton navigateur (syntaxe ~MySQL). Privée à chaque élève. |
| 🌐 **MySQL Partagé** | Vraie base MySQL visible par tous. Notifications en direct aux camarades quand tu modifies. |
| 🐧 **Linux VM** | JSLinux (Alpine, Buildroot) ou v86 au choix. Tourne à 100 % dans le navigateur. |
| 📁 **Fichiers** | Dossier partagé : création, upload, édition, téléchargement, suppression — synchro live. |
| 📝 **Éditeur** | Texte / SQL / bash / markdown. Ctrl+S pour sauver. |
| 📌 **Mémo classe** | Un fichier `memo-classe.md` unique éditable par tous. |
| 💬 **Chat** | Barre permanente en bas, historique persistant (500 derniers). Indicateur de frappe, non-lus. |
| 🎤 **Messages vocaux** | Bouton micro à gauche de l'input. Clic → enregistre → clic → envoie. Max 2 min / 5 Mo. |
| 👥 **Présence** | Liste des camarades connectés en haut à gauche. |

---

## 6. Messages vocaux — notes techniques

- Utilise l'**API MediaRecorder** du navigateur : aucune installation côté élève.
- Demande l'autorisation du microphone à la première utilisation. **Sur HTTPS** (Render ✓) le navigateur mémorise le choix.
- Formats supportés : webm/opus (Chrome, Firefox), ogg (Firefox), mp4/aac (Safari/iOS).
- Les fichiers audio sont stockés dans `data/audio/` et servis uniquement aux utilisateurs connectés.
- Sur Render gratuit, ces fichiers sont éphémères (voir section 4).

---

## 7. Structure du projet

```
pso-2026-ch/
├── package.json
├── server.js              # Backend Express + Socket.io + MySQL + audio
├── render.yaml            # Blueprint Render.com
├── .nvmrc                 # Node 20
├── .env.example
├── .gitignore
├── README.md
├── start.sh / start.bat   # Lancement rapide en local
├── scripts/
│   └── seed.sql           # Exemples de tables MySQL partagées
├── data/                  # Généré au premier lancement
│   ├── users.json
│   ├── chat.json
│   ├── owners.json
│   ├── files/             # Fichiers partagés
│   └── audio/             # Messages vocaux du chat
└── public/
    ├── login.html
    ├── index.html         # Bureau
    ├── style.css
    └── app.js             # Client (fenêtres, apps, socket, recorder)
```

---

## 8. Changer un mot de passe / ajouter un élève

Édite `data/users.json` (ou supprime-le pour régénérer). Hash bcrypt :

```bash
node -e "console.log(require('bcryptjs').hashSync('monNouveauMdp', 10))"
```

Sur Render : le filesystem étant éphémère, si tu veux des mots de passe personnalisés persistants, ajoute-les en dur dans `server.js` (section "Bootstrap des données").

---

## 9. Variables d'environnement

| Variable | Rôle | Défaut |
|---|---|---|
| `PORT` | Port d'écoute HTTP | `3000` |
| `NODE_ENV` | `production` active les cookies sécurisés et la TLS MySQL | - |
| `SESSION_SECRET` | Clé de signature des cookies de session | auto-généré par Render |
| `DATA_DIR` | Chemin du dossier de données | `./data` |
| `MYSQL_URL` | URL complète MySQL (`mysql://user:pass@host:port/db`) | - |
| `MYSQL_HOST` / `MYSQL_PORT` / `MYSQL_USER` / `MYSQL_PASSWORD` / `MYSQL_DATABASE` | Identifiants discrets | - |
| `MYSQL_SSL` | Mets `false` pour désactiver la TLS en prod | `true` en prod |

---

## 10. Dépannage

| Symptôme | Solution |
|---|---|
| Render reste sur "Building…" 10 min | Regarde les logs du service, une erreur de build `npm install` s'affichera. |
| "Application failed to respond" au 1er accès | Normal : Render réveille l'app, rafraîchis 30s plus tard. |
| 🔴 MySQL KO | Pas de variable MYSQL configurée, ou identifiants faux, ou base suspendue. Clique "🔁 Reconnecter" dans la fenêtre MySQL Partagé. |
| Micro refusé | Le navigateur a mémorisé "Bloqué". Clique l'icône 🔒/🎤 dans la barre d'adresse → autoriser. |
| Audio ne s'enregistre pas sur iPhone | Safari ≥ 14.3 requis. Mets à jour iOS. |
| Linux VM blanche | L'émulateur refuse l'iframe → clique "Ouvrir dans un nouvel onglet". |
| Fichiers disparus après un moment | Plan gratuit Render : filesystem éphémère (voir section 4). |

---

## 11. Sécurité

- L'app utilise des cookies de session HTTP-only, `secure` en prod.
- Mots de passe stockés en bcrypt.
- **N'expose pas** de données sensibles dans la base MySQL partagée : tous les comptes peuvent la lire/écrire (c'est voulu pour la formation).
- Change `SESSION_SECRET` si tu clones le repo (Render le fait automatiquement).
- Le chat et les audios sont en clair sur le serveur.

---

Bonne formation ! 🐧🗄️💻🎤
# pso26

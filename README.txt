Depot public offsets CS2 (fichier chiffre uniquement).

Contenu public :
  - offsets.sealed  (offsets + client_dll + buttons chiffres AES-256-GCM)
  - manifest.json   (date de MAJ, pas de secrets)

Initialiser une fois :
  cd ce dossier
  git init
  git branch -M main
  gh auth login
  gh repo create CSVA-cs2-offsets --public --source=. --remote=origin --push

Puis dans cs2_offsets/remote_config.json :
  "git_repo_path": "CHEMIN_VERS_CE_DOSSIER"

Dans overlay/offsets_repo.json :
  "bundle_url": "https://raw.githubusercontent.com/TON_USER/CSVA-cs2-offsets/main/offsets.sealed"

IMPORTANT — depot prive (ex. trigerbot) :
  raw.githubusercontent.com renvoie 404 dans le navigateur meme si git push OK.
  Il faut un depot PUBLIC dedie (seulement offsets.sealed + manifest) :
    offsets-public-repo\creer_repo_github.bat
  Puis mettre a jour l URL dans l exe :
    py -3.11 license_admin\encode_bundle_url.py "https://raw.githubusercontent.com/TON_USER/CSVA-cs2-offsets/main/offsets.sealed"

MAJ : lancer cs2_offsets/publisher_lancer.bat
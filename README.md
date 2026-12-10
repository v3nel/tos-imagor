# imagor for TOS 7 App Center

Packaging repository: **tos-imagor** — https://github.com/v3nel/tos-imagor

This tree builds two TerraMaster TOS 7 App Center Docker packages for [imagor](https://github.com/cshum/imagor), a fast, secure image processing server built on libvips (resize, crop, filters) driven by signed URLs, reading source images from a folder on the NAS. One archive per architecture, from the same sources: `x86_64` (AMD64) and `aarch64` (ARM64).

The packaging in this repository (Compose templates, language file, icon, build scripts and this README) is Copyright (c) 2026 Venel, under the MIT License in `LICENSE`. imagor itself remains Copyright (c) imagor contributors, Apache-2.0. This repository does not vendor the application. See `NOTICE`.

`publisher` in `config.ini` and `auth` in all 26 language sections are `Venel`. `help` stays the upstream issue tracker, https://github.com/cshum/imagor/issues. `official` stays https://github.com/cshum/imagor. No `TZ` value is set: the NAS decides the timezone (guide chapter 9, rule 7).

Pinned image, Docker Hub only: `shumc/imagor:1.10.7`.

| TOS architecture | OCI manifest |
|---|---|
| `x86_64` (linux/amd64) | `sha256:0332668c3f7d1012007954cd1291f1e120332a10ebd334ba84b3bb93db750c15` |
| `aarch64` (linux/arm64) | `sha256:3f8eef9dfcde287bb09ddec03883624e23fbd3e5d1df1bd6e989e7090710d615` |

Host port `18104`, user `nobody` (`65534:65534`), `cap_drop: ALL`, `no-new-privileges`. **It is inert until you set `IMAGOR_SECRET`**: without a secret every image request returns 403 (verified), and `IMAGOR_UNSAFE` is never set. Source images are read-only from `./images`; the HTTP loader is disabled so a signed URL cannot make the server fetch remote addresses.

Build both archives and run the official self-test: `make`. Official self-test on 9 December 2026 (`TOSAppSelfTestingTool` 1.0.3), both archives and both source directories: **check passed, 1 warning** (`D16`: relative `./images` bind mount, a supported form per guide 9.3).

| Archive | SHA-256 |
|---|---|
| `dist/imagor_x86_64.tar.gz` | `e8ac1d1700c0530e31bf0f1d38b322ae58d2fbb59b81d9674df08f55ab8cc898` |
| `dist/imagor_aarch64.tar.gz` | `5623bcbcb0ddfc568e522047d93c56cc81e5e6adcb4b1ced4c2afc82d36e31e0` |

The same sums are in `SHA256SUMS`. The build is reproducible. Not verified on a real TOS NAS: see the test table below.

---

# Paquet TOS 7 App Center pour imagor

Paquet Docker pour le centre d'applications TerraMaster TOS 7 : [imagor](https://github.com/cshum/imagor) (Apache-2.0), serveur de traitement d'images rapide et sûr, basé sur libvips (redimensionnement, recadrage, filtres), piloté par des URL signées, qui lit les images sources dans un dossier du NAS. Deux archives, `x86_64` (AMD64) et `aarch64` (ARM64), à partir des mêmes sources.

Guide suivi : [terramaster-tos/tos-app-pkg-tools](https://github.com/terramaster-tos/tos-app-pkg-tools) **v2.7**, chapitres 8, 9, 15 et 16. Outil officiel : `TOSAppSelfTestingTool` **v1.0.3-beta**.

## Ce qui a été construit

Chaque archive contient exactement les quatre fichiers du chapitre 9.2 : `config.ini`, `imagor.lang` (26 langues), `imagor.svg` (icône originale, pas le logo amont) et `docker-compose.yml` (Compose 3.8, image épinglée par empreinte, utilisateur `65534:65534`, contrôle de santé).

| Chemin | Contenu |
|---|---|
| `package/templates/` | Modèles `config.ini` et `docker-compose.yml` |
| `package/common/` | Fichier de langue et icône |
| `package/x86_64/`, `package/aarch64/` | Arbres rendus |
| `image-lock.json` | Version et empreintes SHA-256 |
| `scripts/build.sh`, `Makefile` | Construction et contrôle |
| `dist/` | Archives, sommes SHA-256, rapports de l'outil officiel |
| `LICENSE` / `NOTICE` | MIT pour le packaging (Venel) ; imagor reste Apache-2.0 |

L'identifiant est `imagor`. Catégories : `Photography_Video`, `Development_Tools`. Page d'accueil sur le port `18104` : `path` = `http://${ip}:18104`, `open_path` = `true`, `x-app-meta` présent. L'usage réel est une API par URL signées.

## Version épinglée

Image `shumc/imagor:1.10.7` (Docker Hub), index `sha256:ba4f0c7f3e7ed6090a601a94d27a54ab92d87ba2f28285985b3aebf31c535d66`, résolue le 9 décembre 2026. Chaque paquet épingle le manifeste de son architecture (tableau ci-dessus), pas l'index. L'étiquette `latest` n'est pas utilisée. L'image fixe l'utilisateur `nobody` (65534) et contient `curl`, utilisé pour le contrôle de santé. Les variables des chargeurs n'ont **pas** le préfixe `IMAGOR_` (`FILE_LOADER_BASE_DIR`, `HTTP_LOADER_DISABLE`) : une première version du paquet utilisait un nom inexistant et imagor tentait de télécharger `https://test.png` ; c'est corrigé et vérifié.

## Construire

```bash
make
```

Le script télécharge `TOSAppSelfTestingTool_amd64` v1.0.3-beta (SHA-256 vérifié), régénère les arbres, produit des archives reproductibles et relance l'outil officiel.

## Installation et utilisation

1. Installer et activer **DockerEngine**, puis installer l'archive qui correspond au processeur (`uname -m` : `x86_64` ou `aarch64`).
2. Éditer le Compose installé (`<volume>/@apps/DockerEngine/application/imagor/docker-compose.yml`) : mettre dans `IMAGOR_SECRET=` une longue valeur aléatoire (par exemple `openssl rand -hex 32`), puis recréer le conteneur. **Ne jamais activer `IMAGOR_UNSAFE`**.
3. Déposer les images sources dans `/Volume<N>/DockerAppData/imagor/images`.
4. Construire des URL signées : `/<signature>/fit-in/200x200/photo.jpg`, avec `signature` = HMAC-SHA1 du chemin (`fit-in/200x200/photo.jpg`) avec le secret, en base64 « URL-safe ». Documentation : https://github.com/cshum/imagor.

Une application Docker n'est pas mise à jour par la plateforme (chapitre 9.6.2) : nouvelle version = désinstallation puis réinstallation. Les données sont conservées sauf si l'utilisateur coche la suppression.

## Données et droits

| Élément | Valeur |
|---|---|
| Utilisateur du conteneur | `65534:65534` (`nobody`) |
| Capacités | `cap_drop: ALL`, `no-new-privileges` |
| Données | `./images` vers `/data` en lecture seule (images sources) ; aucun état à sauvegarder |
| Réseau | port hôte `18104` vers le port conteneur `8000`, HTTP |
| Limites | 1 CPU, 512 Mo |
| Contrôle de santé | `curl` sur `/` |
| Absents | `privileged`, `network_mode: host`, `docker.sock`, `cap_add`, fuseau `TZ` |

Le secret protège l'usage du serveur : sans lui, personne ne peut lui faire traiter d'image. Le chargeur HTTP est coupé pour éviter qu'une URL signée serve à interroger des adresses distantes ou internes ; pour traiter des images distantes, il faut le réactiver en connaissance de cause.

## Ce qui a été testé

| Test | Résultat |
|---|---|
| `TOSAppSelfTestingTool -c` sur les deux archives et les deux dossiers | **check passed**, 1 avertissement (`D16`, `./images`) |
| `docker compose config` sur le Compose rendu | Valide (Compose v5.7.1 ; clé `version` signalée obsolète, conservée car le chapitre 9 exige un Compose 3.8) |
| `x86_64`, URL signée avec un secret de test et une image PNG 64×64 | Réponse 200 `image/png`, image 32×32 valide (`fit-in/32x32`) |
| `x86_64`, signature fausse / mode `unsafe` / URL distante signée | 403 / 403 / 404 |
| `aarch64` (**émulation QEMU**) | Mêmes résultats |
| Sans `IMAGOR_SECRET` (valeur du paquet) | Page d'accueil 200 ; tout traitement d'image refusé (403) |
| Installation réelle sur un NAS TOS 7 | **Non faite** : aucun NAS ni VM TOS disponible |

Avertissement `D16` de l'outil officiel : montage(s) relatif(s) `./images`, forme que le guide (chapitre 9.3) cite comme prise en charge. Les tests simulent le `chown` que la plateforme fait sur les dossiers montés ; le comportement réel de TOS n'a pas été vérifié.

## Liste de contrôle avant soumission (chapitre 16)

| Contrôle | État |
|---|---|
| `config.ini` JSON valide, champs exigés présents, `low_version` = `7.0` | Fait |
| `open_path: true`, `path` en `http://${ip}:18104`, `x-app-meta` présent | Fait |
| `depend` contient `DockerEngine` ; `relation` contient `docker` et `DockerEngine` | Fait |
| 26 langues, `name`/`auth`/`descript` non vides, UTF-8 sans BOM, LF | Fait |
| Icône SVG nommée comme l'identifiant, moins de 50 balises | Fait |
| Image Docker Hub épinglée par empreinte, pas de `latest`, pas de `ghcr.io` | Fait |
| Pas de root, `privileged`, réseau host ni `docker.sock` ; aucun secret dans le Compose | Fait |
| Aucun port système réservé | Fait |
| Dépôt public avec une Release contenant les deux archives | À faire par le propriétaire |
| Identifiant `imagor` libre sur le portail développeur | À vérifier par le propriétaire |
| Essai sur un vrai TOS 7 (x86_64 et aarch64) | À faire |

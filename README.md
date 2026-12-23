# Annuaire centralisé + SSO (Authentik)

Configs de mon projet P_SYS-159 (ETML, CIN3B) : un annuaire d'école avec Authentik, exposé en LDAP et en SSO (OIDC), le tout sur Proxmox.

## Architecture

Réseau `192.168.100.0/24`, domaine interne `mystral.internal`.

| ID  | Service       | IP   | Rôle                                         |
|-----|---------------|------|----------------------------------------------|
| 100 | Client (VM)   | .50  | Poste de test                                |
| 101 | Authentik     | .20  | Annuaire, SSO (OIDC) et outpost LDAP         |
| 102 | bind9-dns     | .10  | DNS (zones directe et inverse)               |
| 103 | Caddy         | .11  | Reverse proxy HTTPS (CA interne)             |
| 104 | Grafana       | .21  | Connecté en SSO (OIDC), supervision InfluxDB |
| 105 | BookStack     | .22  | Connecté en LDAP                             |

## Contenu du dépôt

Un dossier par service, tel que collecté sur l'infra :

- `proxmox/` : réseau de l'hôte, `storage.cfg`, configs des LXC et des VM
- `bind9/` : `named.conf.*` et zones
- `caddy/` : `Caddyfile` et certificat racine (public)
- `authentik/` : `compose.yml`, `env`, export blueprint
- `grafana/` : `grafana.ini`, provisioning
- `influxdb/` : config et buckets
- `bookstack/` : `env` et vhost Apache

## Authentik en bref

- Groupes hiérarchiques : `ecole` > `gouvernance` / `enseignants` / `eleves` > classes
- Provider LDAP (base DN `dc=mystral,dc=internal`) via l'outpost, compte de service `svc-ldap`
- Provider OAuth2 pour Grafana, scope `school` qui renvoie les groupes de l'utilisateur
- **MFA (TOTP)** : stage de validation dans `default-authentication-mfa-validation`, enrôlement forcé à la première connexion
- **Flow `ldap-bind-flow`** : flow de bind de l'outpost LDAP, sans MFA (l'outpost ne sait pas gérer une demande de code)

## Secrets

Les secrets (mots de passe, tokens, clés) sont **masqués** (`<REDACTED>`) par le script de collecte. Les valeurs réelles ne sont jamais commitées.

## Régénérer les configs

Sur l'hôte Proxmox, en root :

```bash
./collect-configs.sh
```

Le script produit une archive `collect-configs-<date>.tar.gz` à décompresser dans le dépôt, puis :

```bash
git add -A && git commit -m "Mise à jour des configs" && git push
```

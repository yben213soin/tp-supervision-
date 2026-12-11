# Architecture Centralisée de Synchronisation Horaire (NTP), Journalisation Sécurisée (Rsyslog TLS) et Supervision (Zabbix 7.0)

Ce dépôt contient la documentation complète, les configurations et les scripts d'automatisation permettant de déployer de bout en bout une infrastructure sécurisée de synchronisation horaire, de collecte centralisée de journaux chiffrés et de supervision proactive sur trois machines virtuelles Linux.

---

## 1. Architecture Générale et Plan d'Adressage

L'infrastructure repose sur un réseau privé isolé (**Host-only** : `192.168.10.0/24`) dédié aux flux d'administration, de synchronisation, de journalisation et de supervision. Une seconde interface réseau (**NAT**) configurée en DHCP assure l'accès temporaire aux dépôts logiciels officiels.

| Nœud | Système d'Exploitation | Interface Privée (`ens33`) | Interface Internet (`ens37`) | Ports & Protocoles | Rôle dans l'Infrastructure |
| :--- | :--- | :--- | :--- | :--- | :--- |
| **VM1-NTP** | Rocky Linux 9.8 | `192.168.10.5/24` | DHCP (NAT) | `UDP/123` (in), `TCP/10050` (in), `TCP/6514` (out) | Serveur NTP maître (`chronyd`), émetteur Rsyslog TLS et agent Zabbix |
| **VM2-Rsyslog** | Ubuntu Server | `192.168.10.10/24` | DHCP (NAT) | `TCP/6514` (in), `TCP/10050` (in), `UDP/123` (out) | Collecteur centralisé de logs chiffrés TLS (`GnuTLS`), client NTP et agent Zabbix |
| **VM3-Zabbix** | Ubuntu Server | `192.168.10.20/24` | DHCP (NAT) | `TCP/80` (in), `TCP/10051` (in), `TCP/6514` (out) | Serveur de supervision Zabbix 7.0 (Web & API JSON-RPC), client NTP et émetteur TLS |

---

## 2. Préparation Réseau des Trois Machines Virtuelles

> **Important (VMware Workstation) :** Sur chaque machine virtuelle, vérifier que **Network Adapter 1 (`ens33`)** est raccordé au réseau **Host-only** et que **Network Adapter 2 (`ens37`)** est raccordé au réseau **NAT**. Ne jamais définir de passerelle par défaut sur l'interface `Host-only`.

### 2.1 Configuration sur `VM1-NTP` (Rocky Linux 9.8)

```bash
# 1. Définir le nom d'hôte
sudo hostnamectl set-hostname VM1-NTP

# 2. Configurer l'interface privée Host-only (ens33) en IP statique sans passerelle
sudo nmcli connection modify ens33 ipv4.addresses 192.168.10.5/24 ipv4.method manual
sudo nmcli connection up ens33

# 3. Créer et activer le profil DHCP sur la seconde interface NAT (ens37)
sudo nmcli connection add type ethernet ifname ens37 con-name "nat-eth" ipv4.method auto
sudo nmcli connection up "nat-eth"

# 4. Vérifier les adresses IP et la connectivité
ip -brief addr
```

### 2.2 Configuration sur `VM2-Rsyslog` (Ubuntu Server)

```bash
# 1. Définir le nom d'hôte
sudo hostnamectl set-hostname VM2-Rsyslog

# 2. Configurer Netplan (/etc/netplan/00-installer-config.yaml)
cat << 'EOF' | sudo tee /etc/netplan/00-installer-config.yaml
network:
  version: 2
  ethernets:
    ens33:
      dhcp4: no
      addresses: [192.168.10.10/24]
    ens37:
      dhcp4: yes
EOF

# 3. Appliquer la configuration réseau
sudo chmod 600 /etc/netplan/00-installer-config.yaml
sudo netplan apply
ip -brief addr
```

### 2.3 Configuration sur `VM3-Zabbix` (Ubuntu Server)

```bash
# 1. Définir le nom d'hôte
sudo hostnamectl set-hostname VM3-Zabbix

# 2. Configurer Netplan (/etc/netplan/00-installer-config.yaml)
cat << 'EOF' | sudo tee /etc/netplan/00-installer-config.yaml
network:
  version: 2
  ethernets:
    ens33:
      dhcp4: no
      addresses: [192.168.10.20/24]
    ens37:
      dhcp4: yes
EOF

# 3. Appliquer la configuration réseau et tester le ping entre les 3 VMs
sudo chmod 600 /etc/netplan/00-installer-config.yaml
sudo netplan apply
ping -c 2 192.168.10.5 && ping -c 2 192.168.10.10
```

---

## 3. Étape 1 : Synchronisation Horaire Centralisée (NTP / Chrony)

### 3.1 Déploiement du Serveur Maître sur `VM1-NTP` (`192.168.10.5`)

Exécuter les commandes suivantes sur **VM1-NTP** :

```bash
# 1. Installer chrony et définir le fuseau horaire
sudo dnf install -y chrony
sudo timedatectl set-timezone Europe/Paris

# 2. Autoriser le sous-réseau privé et activer la diffusion locale Stratum 10
cat << 'EOF' | sudo tee -a /etc/chrony.conf
allow 192.168.10.0/24
local stratum 10
EOF

# 3. Activer le service et ouvrir le port UDP/123 dans firewalld
sudo systemctl enable --now chronyd
sudo firewall-cmd --add-service=ntp --permanent
sudo firewall-cmd --reload

# 4. Vérifier l'état de synchronisation du maître
chronyc tracking
```

### 3.2 Déploiement des Clients NTP sur `VM2-Rsyslog` et `VM3-Zabbix`

Exécuter exactement le même bloc sur **VM2-Rsyslog** puis sur **VM3-Zabbix** :

```bash
# 1. Installer chrony et configurer le fuseau horaire
sudo apt update && sudo apt install -y chrony
sudo timedatectl set-timezone Europe/Paris

# 2. Commenter les pools publics et pointer exclusivement vers VM1-NTP (192.168.10.5)
sudo sed -i 's/^pool /#pool /g' /etc/chrony/chrony.conf
sudo sed -i 's/^server /#server /g' /etc/chrony/chrony.conf
echo "server 192.168.10.5 iburst" | sudo tee -a /etc/chrony/chrony.conf

# 3. Redémarrer le démon et forcer la convergence immédiate
sudo systemctl restart chrony
sudo chronyc burst 4/4

# 4. Vérifier que la source active est bien ^* 192.168.10.5
chronyc sources -v && timedatectl
```

---

## 4. Étape 2 : Centralisation Sécurisée des Journaux (Rsyslog sur TLS)

### 4.1 Génération de la PKI et Configuration du Collecteur sur `VM2-Rsyslog` (`192.168.10.10`)

Exécuter les commandes suivantes sur **VM2-Rsyslog** :

```bash
# 1. Installer rsyslog avec le support GnuTLS et les outils de certificats
sudo apt update && sudo apt install -y rsyslog rsyslog-gnutls gnutls-bin

# 2. Préparer les répertoires de certificats et de stockage centralisé
sudo mkdir -p /etc/rsyslog.d/certs /var/log/remotelogs
sudo chown syslog:adm /var/log/remotelogs
cd /etc/rsyslog.d/certs

# 3. Générer l'Autorité de Certification interne (CA)
sudo certtool --generate-privkey --outfile ca-key.pem
cat << 'EOF' | sudo tee ca.tmpl
cn = "CyberTech Internal CA"
ca
cert_signing_key
expiration_days = 3650
EOF
sudo certtool --generate-self-signed --load-privkey ca-key.pem --template ca.tmpl --outfile ca.pem

# 4. Générer la clé privée et le certificat du serveur collecteur VM2-Rsyslog
sudo certtool --generate-privkey --outfile server-key.pem
cat << 'EOF' | sudo tee server.tmpl
cn = "VM2-Rsyslog"
dns_name = "VM2-Rsyslog"
ip_address = "192.168.10.10"
tls_www_server
encryption_key
signing_key
expiration_days = 3650
EOF
sudo certtool --generate-certificate --load-privkey server-key.pem \
  --load-ca-certificate ca.pem --load-ca-privkey ca-key.pem \
  --template server.tmpl --outfile server-cert.pem

# 5. Appliquer les permissions strictes sur les clés privées
sudo chown -R syslog:syslog /etc/rsyslog.d/certs
sudo chmod 600 /etc/rsyslog.d/certs/*-key.pem
sudo chmod 644 /etc/rsyslog.d/certs/ca.pem /etc/rsyslog.d/certs/server-cert.pem

# 6. Configurer l'écoute TLS sur TCP/6514 et le tri dynamique par hôte
cat << 'EOF' | sudo tee /etc/rsyslog.d/10-tls-server.conf
global(
    DefaultNetstreamDriver="gtls"
    DefaultNetstreamDriverCAFile="/etc/rsyslog.d/certs/ca.pem"
    DefaultNetstreamDriverCertFile="/etc/rsyslog.d/certs/server-cert.pem"
    DefaultNetstreamDriverKeyFile="/etc/rsyslog.d/certs/server-key.pem"
)

module(load="imtcp" StreamDriver.Name="gtls" StreamDriver.Mode="1" StreamDriver.AuthMode="anon")
input(type="imtcp" port="6514")

template(name="RemoteLogs" type="string" string="/var/log/remotelogs/%HOSTNAME%/%PROGRAMNAME%.log")
*.* ?RemoteLogs
EOF

# 7. Redémarrer rsyslog et durcir le pare-feu UFW
sudo systemctl restart rsyslog
sudo ufw allow from 192.168.10.5 to any port 6514 proto tcp
sudo ufw allow from 192.168.10.20 to any port 6514 proto tcp
sudo ufw allow from 192.168.10.20 to any port 10050 proto tcp
sudo ufw allow from 192.168.10.0/24 to any port 22 proto tcp
sudo ufw --force enable

# 8. Vérifier l'écoute sur le port 6514
sudo ss -tlnp | grep 6514 && sudo ufw status
```

### 4.2 Configuration de l'Émetteur TLS sur `VM1-NTP` (`192.168.10.5` — Rocky Linux 9)

Exécuter les commandes suivantes sur **VM1-NTP** :

```bash
# 1. Installer le module GnuTLS pour rsyslog
sudo dnf install -y rsyslog-gnutls

# 2. Récupérer le certificat racine ca.pem depuis VM2-Rsyslog
sudo mkdir -p /etc/rsyslog.d/certs
scp sysadmin@192.168.10.10:/etc/rsyslog.d/certs/ca.pem /tmp/ca.pem
sudo mv /tmp/ca.pem /etc/rsyslog.d/certs/ca.pem
sudo chmod 644 /etc/rsyslog.d/certs/ca.pem

# 3. Configurer l'envoi chiffré résilient avec file d'attente disque
cat << 'EOF' | sudo tee /etc/rsyslog.d/90-forward-tls.conf
global(
    DefaultNetstreamDriver="gtls"
    DefaultNetstreamDriverCAFile="/etc/rsyslog.d/certs/ca.pem"
)

*.* action(
    type="omfwd"
    Target="192.168.10.10"
    Port="6514"
    Protocol="tcp"
    StreamDriver="gtls"
    StreamDriverMode="1"
    StreamDriverAuthMode="anon"
    queue.type="LinkedList"
    queue.filename="fwdRule1"
    queue.saveOnShutdown="on"
    action.resumeRetryCount="-1"
)
EOF

# 4. Restaurer le contexte SELinux (indispensable sur Rocky Linux 9) et redémarrer
sudo restorecon -Rv /etc/rsyslog.d/
sudo systemctl restart rsyslog

# 5. Envoyer un journal de test
logger -t TEST_CYBERTECH "Journal TLS valide depuis VM1-NTP"
```

### 4.3 Configuration de l'Émetteur TLS sur `VM3-Zabbix` (`192.168.10.20` — Ubuntu)

Exécuter les commandes suivantes sur **VM3-Zabbix** :

```bash
# 1. Installer le module GnuTLS pour rsyslog
sudo apt update && sudo apt install -y rsyslog-gnutls

# 2. Récupérer le certificat racine ca.pem depuis VM2-Rsyslog
sudo mkdir -p /etc/rsyslog.d/certs
scp sysadmin@192.168.10.10:/etc/rsyslog.d/certs/ca.pem /tmp/ca.pem
sudo mv /tmp/ca.pem /etc/rsyslog.d/certs/ca.pem
sudo chmod 644 /etc/rsyslog.d/certs/ca.pem

# 3. Configurer l'envoi chiffré résilient vers VM2-Rsyslog
cat << 'EOF' | sudo tee /etc/rsyslog.d/90-forward-tls.conf
global(
    DefaultNetstreamDriver="gtls"
    DefaultNetstreamDriverCAFile="/etc/rsyslog.d/certs/ca.pem"
)

*.* action(
    type="omfwd"
    Target="192.168.10.10"
    Port="6514"
    Protocol="tcp"
    StreamDriver="gtls"
    StreamDriverMode="1"
    StreamDriverAuthMode="anon"
    queue.type="LinkedList"
    queue.filename="fwdRule1"
    queue.saveOnShutdown="on"
    action.resumeRetryCount="-1"
)
EOF

# 4. Redémarrer rsyslog et envoyer un journal de test
sudo systemctl restart rsyslog
logger -t TEST_CYBERTECH "Journal TLS valide depuis VM3-Zabbix"
```

---

## 5. Étape 3 : Supervision et Alerting Automatisé (Zabbix 7.0)

### 5.1 Installation du Serveur Zabbix 7.0 LTS sur `VM3-Zabbix` (`192.168.10.20`)

Exécuter les commandes suivantes sur **VM3-Zabbix** :

```bash
# 1. Télécharger et installer le dépôt officiel Zabbix 7.0 LTS
wget https://repo.zabbix.com/zabbix/7.0/ubuntu/pool/main/z/zabbix-release/zabbix-release_latest_7.0+ubuntu24.04_all.deb
sudo dpkg -i zabbix-release_latest_7.0+ubuntu24.04_all.deb
sudo apt update

# 2. Installer le serveur Zabbix, l'interface Web Apache/PHP, MariaDB et l'agent local
sudo apt install -y zabbix-server-mysql zabbix-frontend-php zabbix-apache-conf zabbix-sql-scripts zabbix-agent mariadb-server

# 3. Créer la base de données et l'utilisateur SQL zabbix
sudo mysql -e "CREATE DATABASE zabbix CHARACTER SET utf8mb4 COLLATE utf8mb4_bin;"
sudo mysql -e "CREATE USER 'zabbix'@'localhost' IDENTIFIED BY 'zabbix';"
sudo mysql -e "GRANT ALL PRIVILEGES ON zabbix.* TO 'zabbix'@'localhost';"
sudo mysql -e "SET GLOBAL log_bin_trust_function_creators = 1;"

# 4. Importer le schéma SQL initial de Zabbix
zcat /usr/share/zabbix-sql-scripts/mysql/server.sql.gz | mysql --default-character-set=utf8mb4 -uzabbix -pzabbix zabbix
sudo mysql -e "SET GLOBAL log_bin_trust_function_creators = 0;"

# 5. Renseigner le mot de passe SQL dans la configuration du serveur Zabbix
sudo sed -i 's/^# DBPassword=.*/DBPassword=zabbix/' /etc/zabbix/zabbix_server.conf

# 6. Démarrer et activer les services au démarrage
sudo systemctl restart zabbix-server zabbix-agent apache2
sudo systemctl enable zabbix-server zabbix-agent apache2
```

### 5.2 Déploiement des Agents Zabbix sur `VM1-NTP` et `VM2-Rsyslog`

#### Sur `VM1-NTP` (`192.168.10.5` — Rocky Linux 9)

```bash
# 1. Ajouter le dépôt Zabbix 7.0 EL9 et installer zabbix-agent
sudo rpm -Uvh https://repo.zabbix.com/zabbix/7.0/rhel/9/x86_64/zabbix-release-latest-7.0.el9.noarch.rpm
sudo dnf clean all && sudo dnf install -y zabbix-agent

# 2. Configurer l'agent vers le serveur VM3-Zabbix (192.168.10.20)
sudo sed -i 's/^Server=.*/Server=192.168.10.20/' /etc/zabbix/zabbix_agentd.conf
sudo sed -i 's/^ServerActive=.*/ServerActive=192.168.10.20/' /etc/zabbix/zabbix_agentd.conf
sudo sed -i 's/^Hostname=.*/Hostname=VM1-NTP/' /etc/zabbix/zabbix_agentd.conf

# 3. Ouvrir le port 10050/tcp dans firewalld et démarrer l'agent
sudo firewall-cmd --add-port=10050/tcp --permanent
sudo firewall-cmd --reload
sudo systemctl enable --now zabbix-agent
```

#### Sur `VM2-Rsyslog` (`192.168.10.10` — Ubuntu)

```bash
# 1. Ajouter le dépôt Zabbix 7.0 Ubuntu et installer zabbix-agent
wget https://repo.zabbix.com/zabbix/7.0/ubuntu/pool/main/z/zabbix-release/zabbix-release_latest_7.0+ubuntu24.04_all.deb
sudo dpkg -i zabbix-release_latest_7.0+ubuntu24.04_all.deb
sudo apt update && sudo apt install -y zabbix-agent

# 2. Configurer l'agent vers le serveur VM3-Zabbix (192.168.10.20)
sudo sed -i 's/^Server=.*/Server=192.168.10.20/' /etc/zabbix/zabbix_agentd.conf
sudo sed -i 's/^ServerActive=.*/ServerActive=192.168.10.20/' /etc/zabbix/zabbix_agentd.conf
sudo sed -i 's/^Hostname=.*/Hostname=VM2-Rsyslog/' /etc/zabbix/zabbix_agentd.conf

# 3. Démarrer et activer l'agent (port 10050/tcp déjà autorisé dans UFW à l'étape 4.1)
sudo systemctl enable --now zabbix-agent
```

### 5.3 Provisionnement Automatisé via l'API JSON-RPC Zabbix (sur `VM3-Zabbix`)

Exécuter ce script sur **VM3-Zabbix** pour enregistrer automatiquement les hôtes `VM1-NTP` et `VM2-Rsyslog`, créer les sondes de processus (`proc.num[chronyd]` et `proc.num[rsyslogd]`) et activer les déclencheurs critiques (`priority: 4`) :

```bash
cat << 'EOF' > /tmp/provision_zabbix.py
import json, urllib.request

URL = "http://192.168.10.20/zabbix/api_jsonrpc.php"

def rpc(method, params, token=None):
    payload = {"jsonrpc": "2.0", "method": method, "params": params, "id": 1}
    headers = {"Content-Type": "application/json"}
    if token:
        headers["Authorization"] = f"Bearer {token}"
    req = urllib.request.Request(URL, data=json.dumps(payload).encode(), headers=headers)
    with urllib.request.urlopen(req) as resp:
        res = json.loads(resp.read().decode())
    if "error" in res:
        raise RuntimeError(f"{method} -> {res['error']}")
    return res["result"]

token = rpc("user.login", {"username": "Admin", "password": "zabbix"})
print("Authentification API Zabbix : OK")

grp_id = rpc("hostgroup.get", {"filter": {"name": ["Linux servers"]}}, token)[0]["groupid"]
tpl_id = rpc("template.get", {"filter": {"host": ["Linux by Zabbix agent"]}}, token)[0]["templateid"]

# 1. Déclaration des hôtes VM1-NTP et VM2-Rsyslog
for h in [{"host": "VM1-NTP", "ip": "192.168.10.5"}, {"host": "VM2-Rsyslog", "ip": "192.168.10.10"}]:
    if not rpc("host.get", {"filter": {"host": [h["host"]]}}, token):
        rpc("host.create", {
            "host": h["host"],
            "groups": [{"groupid": grp_id}],
            "templates": [{"templateid": tpl_id}],
            "interfaces": [{"type": 1, "main": 1, "useip": 1, "ip": h["ip"], "dns": "", "port": "10050"}]
        }, token)
        print(f"Hôte créé : {h['host']} ({h['ip']})")

# 2. Création des items proc.num et des déclencheurs critiques (High = 4)
checks = [
    {
        "host": "VM1-NTP",
        "item_name": "Etat du processus chronyd",
        "key": "proc.num[chronyd]",
        "trigger_desc": "Service NTP (chronyd) arrêté sur VM1-NTP",
        "expr": "last(/VM1-NTP/proc.num[chronyd])=0"
    },
    {
        "host": "VM2-Rsyslog",
        "item_name": "Etat du processus rsyslogd",
        "key": "proc.num[rsyslogd]",
        "trigger_desc": "Service Rsyslog arrêté sur VM2-Rsyslog",
        "expr": "last(/VM2-Rsyslog/proc.num[rsyslogd])=0"
    }
]

for c in checks:
    h = rpc("host.get", {"filter": {"host": [c["host"]]}, "selectInterfaces": ["interfaceid"]}, token)[0]
    if not rpc("item.get", {"hostids": [h["hostid"]], "search": {"key_": c["key"]}}, token):
        rpc("item.create", {
            "name": c["item_name"],
            "key_": c["key"],
            "hostid": h["hostid"],
            "type": 0,
            "value_type": 3,
            "interfaceid": h["interfaces"][0]["interfaceid"],
            "delay": "30s"
        }, token)
        print(f"Item créé : {c['host']} -> {c['key']}")
    if not rpc("trigger.get", {"hostids": [h["hostid"]], "search": {"description": c["trigger_desc"]}}, token):
        rpc("trigger.create", {
            "description": c["trigger_desc"],
            "expression": c["expr"],
            "priority": 4
        }, token)
        print(f"Déclencheur créé : {c['trigger_desc']}")
EOF

python3 /tmp/provision_zabbix.py
rm -f /tmp/provision_zabbix.py
```

---

## 6. Commandes de Validation et Tests de Fonctionnement

### 6.1 Contrôle de la Synchronisation NTP
* **Sur `VM1-NTP` (vérifier la liste des clients synchronisés) :**
  ```bash
  hostnamectl && chronyc tracking && sudo chronyc clients
  ```
* **Sur `VM2-Rsyslog` et `VM3-Zabbix` (vérifier l'alignement horaire sur `192.168.10.5`) :**
  ```bash
  chronyc sources -v && timedatectl
  ```

### 6.2 Contrôle de la Collecte Centralisée TLS (sur `VM2-Rsyslog`)
```bash
# Vérifier l'écoute TCP/6514 et le pare-feu UFW
sudo ss -tlnp | grep 6514 && sudo ufw status

# Vérifier la séparation des répertoires et la réception des logs chiffrés
sudo ls -la /var/log/remotelogs/
sudo tail -n 3 /var/log/remotelogs/VM1-NTP/TEST_CYBERTECH.log /var/log/remotelogs/VM3-Zabbix/TEST_CYBERTECH.log
```

### 6.3 Contrôle des Agents et Test de Basculement d'Alerte Zabbix
* **Sur `VM3-Zabbix` (vérifier que les 3 agents affichent `'available': '1'`) :**
  ```bash
  python3 -c '
  import json, urllib.request
  url = "http://192.168.10.20/zabbix/api_jsonrpc.php"
  def rpc(m, p, t=None):
      h = {"Content-Type": "application/json", **({"Authorization": f"Bearer {t}"} if t else {})}
      return json.loads(urllib.request.urlopen(urllib.request.Request(url, json.dumps({"jsonrpc":"2.0","method":m,"params":p,"id":1}).encode(), h)).read())["result"]
  t = rpc("user.login", {"username": "Admin", "password": "zabbix"})
  for h in rpc("host.get", {"output": ["host"], "selectInterfaces": ["ip", "available", "error"]}, t):
      print(h["host"], h["interfaces"])
  '
  ```
* **Simulation d'incident (arrêt puis redémarrage de `chronyd` sur `VM1-NTP`) :**
  ```bash
  # Sur VM1-NTP : stopper le service NTP
  sudo systemctl stop chronyd

  # Attendre 35s puis interroger les alertes actives depuis VM3-Zabbix :
  python3 -c '
  import json, urllib.request
  url = "http://192.168.10.20/zabbix/api_jsonrpc.php"
  def rpc(m, p, t=None):
      h = {"Content-Type": "application/json", **({"Authorization": f"Bearer {t}"} if t else {})}
      return json.loads(urllib.request.urlopen(urllib.request.Request(url, json.dumps({"jsonrpc":"2.0","method":m,"params":p,"id":1}).encode(), h)).read())["result"]
  t = rpc("user.login", {"username": "Admin", "password": "zabbix"})
  print("Problèmes actifs :", rpc("problem.get", {"output": ["eventid", "name", "severity"]}, t))
  '

  # Sur VM1-NTP : relancer le service NTP (l'alerte se résout automatiquement)
  sudo systemctl start chronyd
  ```

---

## 7. Synthèse des Problèmes Rencontrés et Résolutions

| Incident / Symptôme | Cause Racine | Solution Appliquée |
| :--- | :--- | :--- |
| **Échec du ping et de la synchro NTP vers `192.168.10.5`** | Inversion des cartes réseau dans VMware sur `VM1` : l'interface `ens33` (`192.168.10.5`) était connectée au réseau `NAT` au lieu de `Host-only`. | Réaffectation de *Network Adapter 1* sur **Host-only** et *Network Adapter 2* sur **NAT** dans VMware Workstation. |
| **Échec DNF / DNS sur Rocky Linux (`Could not resolve host`)** | La seconde carte réseau (`ens37`, mode NAT) ajoutée à chaud n'avait pas de profil actif dans NetworkManager. | Création du profil DHCP via `sudo nmcli connection add type ethernet ifname ens37 con-name "nat-eth" ipv4.method auto`. |
| **Absence du répertoire `VM1-NTP` dans `/var/log/remotelogs/`** | Sous Rocky Linux 9, **SELinux** (`Enforcing`) bloquait l'accès de `rsyslogd` à `ca.pem` (label `user_tmp_t` conservé après transfert via `/tmp`). | Re-labellisation via `sudo restorecon -Rv /etc/rsyslog.d/` (`syslog_conf_t`) puis `sudo systemctl restart rsyslog`. |
| **Erreur API Zabbix `trigger.create` (`Incorrect item key`)** | L'API Zabbix impose que la clé supervisée existe déjà comme élément (*item*) actif sur l'hôte avant la création du déclencheur. | Création préalable des items natifs `proc.num[chronyd]` et `proc.num[rsyslogd]` via `item.create` avant l'appel à `trigger.create`. |

---

## 8. Génération du Rapport Technique PDF (LaTeX)

1. Placer les 6 captures d'écran nommées `1.png` à `6.png` dans le même répertoire que le script `generer_rapport.py`.
2. Installer la chaîne de compilation LaTeX si nécessaire puis exécuter le générateur :
   ```bash
   sudo apt update && sudo apt install -y texlive-latex-recommended texlive-latex-extra texlive-lang-french
   python3 generer_rapport.py
   ```
3. Le script génère automatiquement `rapport_tp_supervision.tex` et compile le rendu final **`rapport_tp_supervision.pdf`**.
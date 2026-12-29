# FortiGate-Automatisierung mit Ansible

> **Summary (EN):** Declarative management of FortiGate address objects and firewall policies with Ansible (`fortinet.fortios` collection) via the FortiOS REST API – idempotent, with Ansible Vault for the API token, TLS verification and a single `site.yml` entry point.

Zweites Projekt nach der [Python-REST-API-Automatisierung](https://github.com/rezwanulh/fortigate-api-automation): dieselben Aufgaben, diesmal **deklarativ** mit Ansible. Statt Ablauflogik wird der **Soll-Zustand** beschrieben – Ansible entscheidet selbst, ob angelegt, geändert oder nichts getan wird.

## Was dieses Projekt zeigt

| Fähigkeit | Wo |
|---|---|
| Inventar mit Gruppen und `group_vars` | `inventory/` |
| Verbindung über die REST API (`httpapi`) statt SSH | `inventory/group_vars/fortigates/vars.yml` |
| API-Token verschlüsselt mit Ansible Vault | `vault.yml` (nicht im Repository), Vorlage: `vault.yml.example` |
| Trennung von Daten (WAS) und Logik (WIE) | `firewall.yml` ↔ `playbooks/` |
| Idempotenz mit `state: present` / `state: absent` | `02_addresses.yml`, `03_remove_addresses.yml`, `04_policies.yml` |
| Drift-Erkennung und -Korrektur | `--check --diff`, danach regulärer Lauf |
| Ein Einstiegspunkt in Abhängigkeitsreihenfolge | `site.yml` (erst Adressen, dann Policies) |

## Lab-Aufbau

```
Windows-PC ── VMware Workstation (NAT 192.168.81.0/24)
                 └── EVE-NG (192.168.81.128)  ← Ansible Control Node
                       └── FortiGate-VM 7.6 (192.168.81.129)
```

## Projektstruktur

```
ansible.cfg                          Projekteinstellungen
requirements.yml                     benötigte Collections
site.yml                             wendet den gesamten Soll-Zustand an
inventory/
  hosts.yml                          WELCHE Geräte
  group_vars/fortigates/
    vars.yml                         WIE verbunden wird
    firewall.yml                     WAS konfiguriert wird (Adressen, Policies)
    vault.yml.example                Vorlage für den verschlüsselten Token
playbooks/
  01_get_addresses.yml               Adressobjekte lesen
  02_addresses.yml                   Adressobjekte anlegen/aktualisieren
  03_remove_addresses.yml            Adressobjekte entfernen
  04_policies.yml                    Firewall-Policies anlegen/aktualisieren
```

## Schnellstart

```bash
python3 -m venv venv
source venv/bin/activate
pip install ansible-core
ansible-galaxy collection install -r requirements.yml

# Vault-Passwort erzeugen (wird von Git ignoriert)
openssl rand -base64 32 > .vault_pass
chmod 600 .vault_pass
echo "vault_password_file = .vault_pass" >> ansible.cfg

# Token eintragen und verschlüsseln
cp inventory/group_vars/fortigates/vault.yml.example inventory/group_vars/fortigates/vault.yml
vim inventory/group_vars/fortigates/vault.yml
ansible-vault encrypt inventory/group_vars/fortigates/vault.yml

# Vorschau, dann anwenden
ansible-playbook site.yml --check --diff
ansible-playbook site.yml
```

Die Lab-CA muss im System-Truststore des Control Nodes hinterlegt sein, da `httpapi` die System-CAs verwendet:

```bash
cp ca.pem /usr/local/share/ca-certificates/lab-ca.crt
update-ca-certificates
```

## Änderungen vornehmen

Neue Objekte oder Policies werden **nur in `firewall.yml`** ergänzt – die Playbooks bleiben unverändert:

```yaml
lab_policies:
  - policyid: 100
    name: LAB-AI-to-HTTPS
    srcintf: port2
    dstintf: port1
    srcaddr: LAB_AI_ZONE
    dstaddr: all
    service: HTTPS
```

Empfohlener Ablauf: `--check --diff` → Diff prüfen → regulärer Lauf → zweiter Lauf muss `changed=0` zeigen.

## Sicherheitsentscheidungen

- **Least Privilege:** eigener API-User mit eingeschränktem Zugriffsprofil und Trusted Host, kein `super_admin`.
- **Token nicht im Klartext:** Ansible Vault (AES-256). Weder `vault.yml` noch `.vault_pass` liegen im öffentlichen Repository – nur eine Vorlage.
- **TLS-Prüfung aktiv:** `ansible_httpapi_validate_certs: true`, das FortiGate-Zertifikat ist von einer eigenen 2048-Bit-Lab-CA signiert.
- **Sichere Standardwerte:** Policies werden deaktiviert und mit Logging angelegt.
- **Reservierter ID-Bereich:** von Ansible verwaltete Policies nutzen IDs ab 100, damit sie nicht mit manuell angelegten Regeln kollidieren.

## Python oder Ansible?

| | Python-Projekt | Ansible-Projekt |
|---|---|---|
| Stil | imperativ (Ablauf selbst geschrieben) | deklarativ (Soll-Zustand) |
| Idempotenz | eigene `if/elif/else`-Logik | `state: present` / `absent` |
| Viele Geräte | eigene Schleife | Inventar |
| Eigene Prüflogik (z. B. doppelte Regeln) | ✅ | ❌ nicht eingebaut |

In der Praxis ergänzen sich beide: Python prüft, Ansible verteilt.

## Erkenntnisse

- Der Token aus dem Inventar wurde vom Modul nicht automatisch übernommen → explizit über `access_token` übergeben.
- Ansible führt Plays in der geschriebenen Reihenfolge aus und erkennt Abhängigkeiten nicht selbst → `site.yml` legt die Reihenfolge fest und dokumentiert den Grund.
- `--check` meldet `changed` als „würde ändern“; entscheidend sind der Diff und ein zweiter Lauf mit `changed=0`.
- Werte im Format des Geräts angeben (`9.9.9.9 255.255.255.255` statt `/32`), damit der Vergleich idempotent bleibt.

## Nächste Schritte

- Adressgruppen und weitere Objekttypen
- Terraform (Firewall as Code) und eine CI-Pipeline mit `ansible-lint` und Secret-Scanning

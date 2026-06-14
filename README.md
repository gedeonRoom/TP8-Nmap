# TP 7 : Scan Nmap

## Commandes utilisées
```bash
sudo nmap -sS <IP>                          # SYN Scan basique
sudo nmap -sS -sV -O <IP>                  # Détection version + OS
sudo nmap -sS -sV -O <IP> -oN rapport_scan.txt -oX rapport_scan.xml
```

## États des ports
| État | Signification |
|------|--------------|
| Open | Service actif qui répond |
| Closed | Machine présente, rien n'écoute |
| Filtered | Firewall/IDS bloque silencieusement |

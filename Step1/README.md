# Docker Registry con Ansible

Playbook Ansible che configura in locale un container **Docker Registry**, il server che conserva e distribuisce le immagini Docker.

## Cosa fa

1. Scarica (pull) l'immagine `registry`
2. Crea e avvia il container `DockRegistry`, esponendo la porta `5000` (quella standard per docker registry)

## Utilizzo

```bash
ansible-playbook nome_playbook.yml
```
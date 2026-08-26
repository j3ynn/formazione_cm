# Build di container con Ansible

## Obiettivo

L'obiettivo dell'esercizio è utilizzare **Ansible** per creare delle immagini Docker con sistemi operativi differenti e successivamente utilizzarle per creare dei container.

Le immagini devono avere:

- porta 22 disponibile per SSH
- servizio OpenSSH installato
- utente `genericuser`
- accesso tramite chiave SSH
- possibilità per `genericuser` di utilizzare `sudo`

Per l'esercizio ho utilizzato:

- Ubuntu 24.04
- Rocky Linux 9
- Docker
- Ansible

---

## Struttura del progetto

```text
Step2/
├── build-container-play.yml
├── ubuntu/
│   └── Dockerfile
└── rocky/
    └── Dockerfile
```

## 1. Creazione della chiave SSH

Per l'esercizio ho creato una chiave SSH dedicata, senza utilizzare quella già presente sul computer.

```
ssh-keygen -t ed25519 -C "genericuser@docker-lab" -f ~/.ssh/kay_step2_tr3
```

Sono stati creati due file:
```
~/.ssh/kay_step2_tr3
~/.ssh/kay_step2_tr3.pub
```

La prima è la chiave privata e deve rimanere sul computer.
La seconda è la chiave pubblica che verrà utilizzata per permettere a `genericuser` di effettuare il login tramite SSH.

Per visualizzare la chiave pubblica:
```
cat ~/.ssh/kay_step2_tr3.pub
```

## 2. Dockerfile Ubuntu

Ho utilizzato Ubuntu 24.04 come base:
```
FROM ubuntu:24.04
```

Ho installato OpenSSH Server e sudo:
```dockerfile
RUN mkdir /var/run/sshd && \
    apt update && \
    apt upgrade -y && \
    apt install -y openssh-server sudo && \
    ssh-keygen -A
```

Ho configurato SSH creando il file:
```
/etc/ssh/sshd_config.d/genericuser.conf
```
con:
```
PermitRootLogin no
PasswordAuthentication no
PubkeyAuthentication yes
AllowUsers genericuser
```

Ho creato l'utente:
```
RUN useradd -m genericuser
```
e successivamente l'ho aggiunto al gruppo sudo:
```
RUN usermod -aG sudo genericuser
```

La porta SSH viene dichiarata con:
```
EXPOSE 22
```

Infine SSH viene avviato con:
```
ENTRYPOINT ["/usr/sbin/sshd", "-D"]
```

L'opzione `-D` permette al processo SSH di rimanere in foreground e quindi il container rimane attivo.

## 3. Dockerfile Rocky Linux

Per il secondo sistema operativo ho utilizzato:
```
FROM rockylinux:9
```

In Rocky Linux i pacchetti vengono gestiti tramite `dnf`.

Per installare OpenSSH:
```dockerfile
RUN mkdir /var/run/sshd && \
    dnf update -y && \
    dnf install -y openssh-server && \
    ssh-keygen -A
```

Anche in questo caso ho creato il file:
```
/etc/ssh/sshd_config.d/genericuser.conf
```
con:
```
PermitRootLogin no
PasswordAuthentication no
PubkeyAuthentication yes
AllowUsers genericuser
```

Ho creato l'utente:
```
RUN useradd -m genericuser
```
e dichiarato la porta:
```
EXPOSE 22
```

## 4. Verifica della configurazione SSH

Per verificare la configurazione di SSH ho utilizzato:
```
sshd -t
```
Se non viene restituito nessun errore, la configurazione è corretta.

Per controllare i valori effettivamente utilizzati da SSH:
```
sshd -T | grep -E 'permitrootlogin|passwordauthentication|pubkeyauthentication|allowusers'
```

Il risultato atteso è:
```
permitrootlogin no
pubkeyauthentication yes
passwordauthentication no
allowusers genericuser
```

## 5. Build delle immagini con Ansible

Nel playbook ho utilizzato il modulo:
```
community.docker.docker_image
```

Per effettuare una build è necessario specificare:
```
source: build
```
e il percorso della cartella che contiene il Dockerfile:
```
build:
  path: "{{ playbook_dir }}/ubuntu"
```

Esempio:
```yaml
- name: build image ubuntu
  community.docker.docker_image:
    name: umberto
    source: build
    build:
      path: "{{ playbook_dir }}/ubuntu"
```

Per Rocky:
```yaml
- name: build image rocky
  community.docker.docker_image:
    name: rocky-ssh
    source: build
    build:
      path: "{{ playbook_dir }}/rocky"
```

## 6. Esecuzione del playbook

Per eseguire il playbook:
```
ansible-playbook build-container-play.yml
```

Ansible esegue le operazioni definite nel playbook.

## 7. Comandi Docker utilizzati

Per verificare le immagini presenti:
```
docker images
```

Per avviare un container:
```
docker run -d -p 2222:22 --name ubuntu-container umberto
```

Per vedere i container attivi:
```
docker ps
```

Per entrare nel container:
```
docker exec -it ubuntu-container bash
```

Per controllare la configurazione SSH:
```
sshd -t
```

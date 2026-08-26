FROM ubuntu:24.04

RUN mkdir /var/run/sshd && \
    apt update && \
    apt upgrade -y && \
    apt install -y openssh-server sudo && \
    ssh-keygen -A

# Crea la directory necessaria a SSH
# Aggiorna i repository dei pacchetti
# Aggiorna i pacchetti installati
# Installa il server SSH
# Genera le chiavi host necessarie a SSH

# Crea un file di configurazione personalizzato per il servizio SSH
RUN printf '%s\n' \
    'PermitRootLogin no' \
    'PasswordAuthentication no' \
    'PubkeyAuthentication yes' \
    'AllowUsers genericuser' \
    > /etc/ssh/sshd_config.d/genericuser.conf

# -m crea la directory home | -aG sudo append= aggiunge al gruppo senza togliere luser agli altrigruppi,
# G specifica il gruppo in questo caso sudo 
RUN useradd -m genericuser && \
    usermod -aG sudo genericuser

RUN echo "genericuser:2412" | chpasswd

COPY authorized-file/authorized_keys /home/genericuser/.ssh/authorized_keys

# dockerd cambia i permessi quando copia cartelle e file allinterno di un immagine
RUN chmod 700 /home/genericuser/.ssh && chmod 600 /home/genericuser/.ssh/authorized_keys && chown -R genericuser:genericuser /home/genericuser/.ssh

EXPOSE 22

ENTRYPOINT ["/usr/sbin/sshd" , "-D"]
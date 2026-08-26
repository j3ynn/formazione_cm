FROM rockylinux:9

RUN mkdir -p /var/run/sshd && \
    dnf update -y && \
    dnf install -y openssh-server sudo && \
    ssh-keygen -A

RUN printf '%s\n' \
    'PermitRootLogin no' \
    'PasswordAuthentication no' \
    'PubkeyAuthentication yes' \
    'AllowUsers genericuser' \
    > /etc/ssh/sshd_config.d/genericuser.conf

RUN useradd -m genericuser && \
    usermod -aG wheel genericuser

RUN echo "genericuser:2412" | chpasswd

COPY authorized-file/authorized_keys /home/genericuser/.ssh/authorized_keys

# dockerd cambia i permessi quando copia cartelle e file allinterno di un immagine
RUN chmod 700 /home/genericuser/.ssh && chmod 600 /home/genericuser/.ssh/authorized_keys && chown -R genericuser:genericuser /home/genericuser/.ssh

EXPOSE 22

ENTRYPOINT ["/usr/sbin/sshd" , "-D"]

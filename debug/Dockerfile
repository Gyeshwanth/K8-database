FROM almalinux:9
RUN dnf install telnet net-tools iputils curl -y && dnf clean all
RUN useradd roboshop
USER roboshop
CMD ["sleep","100000"]
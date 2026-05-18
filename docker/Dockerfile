FROM fedora:44
RUN dnf install -y ansible-core python3-pip python3 git && \
    dnf clean all
WORKDIR /ansible
CMD ["bash"]

# nayra - Despliegue de Moodle con Ansible (openSUSE)

git clone https://github.com/TU_USUARIO/nayra.git
cd nayra
ansible-galaxy collection install community.mysql community.general
ansible-playbook moodle.yml

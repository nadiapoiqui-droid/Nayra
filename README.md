# Nayra - Despliegue automatizado de Moodle con Ansible

Este proyecto instala y configura Moodle de forma completa en una máquina
openSUSE mediante un único rol de Ansible (`moodle`). El rol instala Apache,
PHP y MariaDB, descarga Moodle, crea la base de datos y deja el sitio listo
para entrar.

Los valores escritos entre `< >` (`<ALIAS>`, `<IP_DESTINO>`, `<USUARIO>`,
`<CONTRASEÑA_SUDO>`) se reemplazan por los valores reales, **sin** los
símbolos `< >`.

## Requisitos previos

- openSUSE Leap 16.0 instalado en la máquina destino.
- Un usuario con permisos sudo en la máquina destino.
- Conectividad de red entre la máquina master y la máquina destino, y salida
  a internet en ambas (para descargar paquetes y Moodle).
- En la máquina master: `git` y `ansible` instalados.

Instalación en la máquina master:

    zypper install -y git ansible sshpass

## Estructura del proyecto

    nayra/
    ├── ansible.cfg
    ├── inventory.ini
    ├── moodle.yml
    ├── README.md
    └── roles/
        └── moodle/
            ├── defaults/main.yml
            ├── handlers/main.yml
            └── tasks/main.yml

- `ansible.cfg`: configuración de Ansible (usa `inventory.ini`).
- `inventory.ini`: máquina destino y sus credenciales.
- `moodle.yml`: playbook que ejecuta únicamente el rol `moodle`.
- `roles/moodle/defaults/main.yml`: variables del despliegue.
- `roles/moodle/tasks/main.yml`: tareas de instalación y configuración.
- `roles/moodle/handlers/main.yml`: reinicio de Apache.

## Uso

1. Clonar el repositorio:

        git clone https://github.com/nadiapoiqui-droid/Nayra.git
        cd Nayra

2. Instalar las colecciones de Ansible:

        ansible-galaxy collection install community.mysql community.general

3. Editar `inventory.ini` con los datos de la máquina destino:

        [moodle]
        <ALIAS> ansible_host=<IP_DESTINO> ansible_user=<USUARIO> ansible_password=<CONTRASEÑA_SUDO> ansible_become_password=<CONTRASEÑA_SUDO>

   Para instalar en la misma máquina donde se ejecuta Ansible, usar:

        [moodle]
        localhost ansible_connection=local

4. Ejecutar el rol:

        ansible-playbook moodle.yml

   La instalación de Moodle tarda varios minutos. No interrumpir el proceso
   hasta que aparezca el resumen final (`PLAY RECAP`) con `failed=0`.

## Acceso a Moodle

Abrir en el navegador:

    http://<IP_DESTINO>/moodle/

| Dato | Valor |
|---|---|
| Usuario | `nayra` |
| Contraseña | `nayra12345` |

## Variables

Se encuentran en `roles/moodle/defaults/main.yml`:

| Variable | Valor por defecto |
|---|---|
| `moodle_admin_user` | `nayra` |
| `moodle_admin_pass` | `nayra12345` |
| `moodle_db_name` | `moodle` |
| `moodle_db_user` | `moodleuser` |
| `moodle_db_pass` | `CambiaEstaClave123!` |
| `moodle_dir` | `/srv/www/htdocs/moodle` |
| `moodle_data` | `/srv/moodledata` |

## Componentes que instala el rol

- Apache 2 con el módulo de PHP 8.
- PHP 8 con las extensiones que exige Moodle.
- MariaDB, con la base de datos y el usuario de Moodle.
- Moodle 5.0 (descarga y instalación por línea de comandos).
- Configuración de Apache (`Alias /moodle`), ajuste de `max_input_vars`,
  contextos de SELinux para `moodledata` y tarea cron de Moodle.

## Verificación

Ejecutar el playbook una segunda vez. Debe terminar con `failed=0` y sin
cambios (`changed=0`), lo que confirma que el rol es idempotente.

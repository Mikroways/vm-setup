# Ansible playbook para configurar workstations de Mikroways

Este repositorio es un playbook de ansible que deja listo un desktop para
trabajar inmediatamente luego de correrlo. Al momento, depende de dos roles:

* [**mikroways.workstation:**](https://galaxy.ansible.com/mikroways/workstation) role público con aplicaciones usadas y configuración
  del shell
* **mikroways.tools:** role privado con un set de herramientas que usamos a
  diario y fueron exclusivamente desarrolladas por Mikroways. Es opcional.

## Instalar roles y requerimientos

Para correr los playbooks se necesita Ansible instalado en un entorno virtual Python,
gestionado con `uv`. El procedimiento varía según el estado del equipo:

### Primera vez en una máquina nueva

Si `uv` no está instalado todavía, instalalo directamente y luego instalá las
dependencias:

```bash
curl -LsSf https://astral.sh/uv/install.sh | sh
uv sync
```

Opcionalmente, para evitar errores por rate limiting de GitHub durante la
instalación de plugins de asdf, exportá el token antes de correr el playbook
(ver [Token de GitHub](#token-de-github)):

```bash
export GITHUB_API_TOKEN=...
```

### Equipo con asdf y direnv

Si ya corriste este playbook antes, asdf ya tiene los plugins de `direnv` y `uv`.
Instalá las versiones (ver [Versiones de asdf](#versiones-de-asdf)). Al entrar
al directorio, direnv activa el entorno automáticamente:

```bash
## Opcional: configurar token de GitHub para evitar rate limiting
cp .envrc.private.sample .envrc.private
# editar .envrc.private y completar GITHUB_API_TOKEN

direnv allow    # solo la primera vez o cuando cambie el .envrc
uv sync
```

Esto deja `ansible-playbook` disponible en el PATH sin necesidad de activar el
venv manualmente. Vagrant también funciona directamente.

Luego de instalar ansible, instalar los roles. `roles-mw.yml` ya incluye todo
lo de `roles.yml`, por lo que los miembros de Mikroways solo necesitan correr
un comando:

```bash
## Si no pertenece a Mikroways:
uv run ansible-galaxy role install -r ansible/requirements/roles.yml

## Si pertenece a Mikroways (incluye el comando anterior):
uv run ansible-galaxy role install -r ansible/requirements/roles-mw.yml
```

> **Nota:** Ansible ignora el `ansible.cfg` del repositorio si el directorio tiene
> permisos de escritura para todos (world-writable). Para evitar el warning y que
> se cargue la configuración correctamente, correr una vez:
>
> ```bash
> chmod o-w .
> ```

Para actualizar los roles:

```bash
git pull
uv sync

## Si no pertenece a Mikroways:
uv run ansible-galaxy role install -r ansible/requirements/roles.yml --force-with-deps --force

## Si pertenece a Mikroways (incluye el comando anterior):
uv run ansible-galaxy role install -r ansible/requirements/roles-mw.yml --force-with-deps --force
```

> **Si el playbook falla con `the role 'X' was not found`:** puede deberse a una
> instalación de roles anterior interrumpida. Cuando `ansible/roles/` ya tiene un
> role instalado, `ansible-galaxy` lo saltea (`already installed, skipping`) y no
> procesa sus dependencias, dejando el resto sin instalar. Solución: correr el
> comando de actualización de arriba (`--force-with-deps --force`), o borrar
> `ansible/roles/` por completo y reinstalar desde cero. Ver
> [#15](https://github.com/Mikroways/vm-setup/issues/15).

## Ejecutar playbook en local

Antes de continuar, es recomendable realizar resguardos de toda configuración del
usuario donde se ejecute el playbook o realizarlo en un usuario nuevo.

Para ejecutar el playbook en caso de que instalemos desde 0 o que realizemos una
actualización debemos ejecutar el siguiente comando:

```bash
## Si no pertenece a Mikroways:
uv run ansible-playbook ansible/playbooks/vm-setup.yml -i ansible/inventory/localhost.yml -K

## Si pertenece a Mikroways (incluye el playbook anterior):
uv run ansible-playbook ansible/playbooks/vm-setup-mw.yml -i ansible/inventory/localhost.yml -K
```

Si ya tenés la workstation configurada y solo querés instalar o actualizar las
herramientas privadas de Mikroways:

```bash
uv run ansible-playbook ansible/playbooks/vm-setup-mw.yml -i ansible/inventory/localhost.yml -K \
  -e mw_tools_only=true
```

## Consideraciones

* Si se está utilizando Pop!\_Os se debe agregar además `-e ansible_distribution=Ubuntu`

* Se aconseja probar el playbook con vagrant para verificar si el SO utilizado
 funcionará con el playbook.

* Si ya utilizabas dotfiles, considerá subir tus cambios porque podrías perder
  alguna de tus personalizaciones.

## Funcionamiento

El playbook sigue la siguiente serie de pasos:

1. Instala paquetes en el sistema tales como docker o podman utilizando el gestor
   de paquetes.
1. Instala herramientas especificas en el directorio: `~/.mikroways/bin` con un
   wrapper para descargar binarios.
1. Configura [asdf](https://asdf-vm.com/) y agrega una serie de plugins. No
   instala versiones: ver [Versiones de asdf](#versiones-de-asdf).
1. Crea las configuraciones propias del entorno dejándolas a disposición en el
   directorio `~/.mikroways/dotfiles`.
1. (opcional) Si se indico la instalación de las herramientas de Mikroways,
   entonces estas se instalaran en la carpeta `~/.mikroways/tools`.

## Versiones de asdf

En las workstations (`ansible/inventory/localhost.yml` y Vagrant), el playbook
agrega los plugins de asdf, pero no instala versiones. Cada persona instala las
versiones que necesita. Por ejemplo, para `direnv`:

```bash
asdf install direnv latest
asdf set --home direnv latest
```

En un directorio con `.tool-versions`, `asdf install` instala las versiones que
pide ese archivo. En este repositorio, instala `uv`.

Para que el playbook instale las versiones de la lista del rol, agregá
`-e workstation_asdf_install_versions=true`.

## Recomendaciones

Una vez instalado tu desktop con este playbook, te recomendamos que agregues en
`$HOME/.envrc` la siguiente configuración:

```bash
use asdf
```

De esta forma, la performance del uso de asdf se ve mejorada por no usar los
shims sino la resolución del shim correspondiente.

Por otro lado, si trabajando con **`kubectl`** deja de funcionar el
autocomplete, entonces proveemos el alias **`mw-fix-kube-completion`** que
debería actualizar el autocomplete que se suele romper entre diferentes
versiones de kubectl que se manejan con asdf.

## Token de GitHub

El token puede ser **Classic** o **Fine-grained**. Para este uso no se necesita
ningún scope ni permiso — solo autenticación.

> **Nota**: La organización Mikroways bloquea fine-grained tokens con lifetime
> mayor a 366 días. Si usás fine-grained, configurá máximo 365 días de expiración.

* **Classic**: [github.com/settings/tokens/new](https://github.com/settings/tokens/new)
  * _Note_: `mw-asdf-rate-limit`
  * _Expiration_: No expiration
  * Sin seleccionar ningún scope

* **Fine-grained**: [github.com/settings/personal-access-tokens/new](https://github.com/settings/personal-access-tokens/new)
  * _Token name_: `mw-asdf-rate-limit`
  * _Description_: `Token para evitar rate limiting de GitHub al instalar plugins de asdf`
  * _Expiration_: 365 days
  * _Repository access_: Public repositories
  * Sin permisos adicionales

## Usar este playbook en un bastion

Ansible corre desde tu equipo y se conecta al destino vía SSH. El equipo destino
no necesita tener Ansible instalado.

Si querés usar directamente este playbook en una vm determinada, proponemos usar
el siguiente comando:

```bash
uv run ansible-playbook ansible/playbooks/vm-setup.yml [-K] \
  -i SOME_USER@10.10.10.10, \
  -e ansible_user=SOME_USER
```

> Dependiendo del usuario remoto, en el ejemplo **SOME_USER**, debe ser
> especificado tanto en la opción `-i` como en `ansible_user`. Además, para usar
> un inventario inline es **fundamental el uso de la coma al final de la IP**.

## ¿Como probar el entorno en Vagrant?

```bash
## Para crear la maquina virtual
uv run vagrant up

## Para ingresar y verificar el entorno
vagrant ssh
```

Para probar también las herramientas privadas de Mikroways (`vm-setup-mw.yml`), una vez
que la VM esté levantada:

```bash
vagrant provision --provision-with mw
```

## Uso en Windows con WSL2

Es posible correr este setup desde Windows utilizando **WSL2 con Ubuntu**. Sin
embargo, hay algunas consideraciones importantes a tener en cuenta.

### Requisitos previos

1. Tener WSL2 instalado con una distribución Ubuntu (20.04 o superior).
2. Clonar el repositorio **dentro del filesystem de Linux**, no en `/mnt/c/` ni
   ninguna ruta montada desde Windows.

### ⚠️ Problema de permisos NTFS (`/mnt/c`)

Si el repositorio se clona en `/mnt/c/Users/...` (filesystem de Windows montado
vía NTFS), Ansible detectará que el directorio tiene permisos `777` e **ignorará
el `ansible.cfg`**, lo que provoca que los roles no se encuentren y el playbook
falle.

Además, `direnv` también puede fallar debido a los permisos world-writable.

**Solución:** Clonar siempre dentro del home de WSL:

```bash
cd ~
git clone <url-del-repo> vm-setup
cd vm-setup
```

### Habilitar systemd (necesario para Docker)

Algunas tareas del playbook (como la configuración de Docker) requieren
`systemd` activo. En WSL2, systemd **no está habilitado por defecto**.

Para habilitarlo, editá (o creá) el archivo `/etc/wsl.conf` dentro de Ubuntu:

```bash
sudo tee /etc/wsl.conf > /dev/null <<'EOF'
[boot]
systemd=true
EOF
```

Luego, desde PowerShell o CMD en Windows, reiniciá la instancia WSL:

```powershell
wsl --shutdown
```

Volvé a abrir Ubuntu y verificá que systemd esté corriendo:

```bash
systemctl is-system-running
```

### Ejecutar el playbook en WSL2

Una vez dentro del directorio correcto (en el filesystem de Linux) y con
systemd habilitado, el flujo es idéntico al de Linux:

```bash
curl -LsSf https://astral.sh/uv/install.sh | sh
uv sync
uv run ansible-galaxy role install -r ansible/requirements/roles.yml
uv run ansible-playbook ansible/playbooks/vm-setup.yml -i ansible/inventory/localhost.yml -K
```

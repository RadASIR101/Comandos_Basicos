
# Comandos Basicos de Gestión de Paquetes en Debian/Ubuntu

* 15-11-2025

```bash
sudo apt update          # Actualiza la lista de paquetes disponibles desde los repositorios configurados.
sudo apt upgrade         # Actualiza todos los paquetes instalados a la última versión disponible.
sudo apt full-upgrade # Actualiza todos los paquetes instalados a la última versión disponible, manejando las dependencias de manera inteligente.
sudo apt install <paquete>  # Instala un paquete específico.
sudo apt remove <paquete>   # Elimina un paquete específico, pero mantiene los archivos
sudo apt purge <paquete>    # Elimina un paquete específico junto con sus archivos de configuración.
sudo apt autoremove        # Elimina paquetes que fueron instalados como dependencias y ya no
sudo apt search <término>   # Busca paquetes que coincidan con el término especificado.
sudo apt show <paquete>     # Muestra información detallada sobre un paquete específico.
```

Estos comandos son esenciales para la gestión de paquetes en sistemas basados en Debian y Ubuntu. Asegúrate de ejecutarlos con privilegios de superusuario (usando `sudo`) para realizar cambios en el sistema.


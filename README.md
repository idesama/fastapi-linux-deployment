# EXPLICACIONES PREVIAS Y REQUISITOS:
* **Uvicorn:** Es el servidor web que ejecuta tu código de FastAPI y escucha las peticiones.
* **Nohup:** Herramienta nativa de Linux para ejecutar programas en segundo plano y evitar que se cierren cuando cierras la terminal.
* **Systemd:** El "jefe" o administrador del sistema en Linux. Gestiona que la aplicación arranque sola con el sistema o se reinicie automáticamente si falla.
* **Firewall:** Para que otros equipos puedan acceder, recuerda abrir el puerto en Linux con:
  `sudo ufw allow 8000/tcp`



# NOHUP LO MAS SENCILLO:

nohup uvicorn main:app --host 0.0.0.0 --port 8000 &

*Nota: Para detener el servidor si usaste este método, ejecuta: `pkill uvicorn`*

---

# ALTERNATIVA CON SYSTEMD:

*⚠️ IMPORTANTE: Systemd exige rutas ABSOLUTAS. Recuerda cambiar el usuario y las rutas de las carpetas si clonas este proyecto en otra máquina.*

## Crear archivo (contrato de servicio)
sudo nano /etc/systemd/system/fastapi.service

## Contenido del contrato:

[Unit]
Description=Servicio de FastAPI Hello World
After=network.target

[Service]
User=TU_USUARIO
WorkingDirectory=RUTA_DE_TU_CARPETA
ExecStart=RUTA_DE_UVICORN main:app --host 0.0.0.0 --port 8000
Restart=always

[Install]
WantedBy=multi-user.target


# COMANDOS PARA SYSTEMD:

## Crear y gestionar servicio:
sudo systemctl daemon-reload
sudo systemctl enable fastapi
sudo systemctl start fastapi
sudo systemctl status fastapi
sudo systemctl restart fastapi
journalctl -u fastapi -f


## Eliminar el servicio:
sudo systemctl stop fastapi
sudo systemctl disable fastapi
sudo rm /etc/systemd/system/fastapi.service
sudo systemctl daemon-reload
sudo systemctl reset-failed

# BARRACUDA

**BARRACUDA.py** es una herramienta desarrollada en Python para realizar pruebas de carga sobre servicios web bajo control propio o con autorización. Permite generar tráfico HTTP mediante solicitudes concurrentes, facilitando la observación del comportamiento, la disponibilidad y la capacidad de respuesta de un servidor.

El proyecto fue desarrollado con fines educativos y de experimentación en entornos controlados.

## Características

- Generación de solicitudes HTTP concurrentes mediante `threading`.
- Compatibilidad con diferentes User-Agents para simular solicitudes de distintos clientes.
- Integración opcional con TOR para enrutar el tráfico a través de diferentes nodos de salida y observar conexiones desde distintas ubicaciones.
- Uso de bibliotecas de Python para gestionar solicitudes HTTP y conexiones SOCKS.

> **Nota sobre TOR:** Es necesario tener una instancia de TOR en ejecución y correctamente configurada para utilizar esta funcionalidad. Debido a las características de su red de enrutamiento, las solicitudes pueden presentar una latencia considerablemente mayor.

## Estadísticas de prueba

Las siguientes estadísticas corresponden al sitio de pruebas utilizado durante el desarrollo:

**Sitio:** https://ddos-barracuda-test.blogspot.com/

### Número de visitas

![Visitas](https://github.com/74lg0/BARRACUDA/assets/111157836/d7daf20d-59f9-4b4a-aedb-bd979338d72d)

### Sistemas operativos y navegadores

![Sistemas operativos y navegadores](https://github.com/74lg0/BARRACUDA/assets/111157836/61cd17d3-722c-42d0-a243-28e9e860a62a)

### Distribución geográfica de las conexiones

![Conexiones por país](https://github.com/74lg0/BARRACUDA/assets/111157836/e76f6444-e82e-4622-af75-5b629eea172f)

## Pruebas de conectividad mediante TOR

Ejemplo de ejecución utilizando la red TOR para observar el comportamiento de las conexiones a través de diferentes nodos de salida.

![Conexiones mediante TOR](https://github.com/74lg0/BARRACUDA/assets/111157836/23cf5026-88e9-4427-be00-3228c543effe)

## Instalación en Linux

### Instalación manual

```bash
sudo apt install tor python3 -y
pip3 install pystyle pysocks requests
pip3 install 'requests[socks]'
```

### Instalación automática

```bash
bash install.sh
```

## Uso responsable

BARRACUDA está destinado exclusivamente a pruebas de carga, evaluación de rendimiento y experimentación en servicios propios o entornos donde se cuente con autorización.

No debe utilizarse para afectar la disponibilidad de servicios de terceros.

## Contribuciones

Si encuentras errores o tienes sugerencias para mejorar el proyecto, puedes contactarme a través de mis redes sociales:

[![Twitter](https://img.shields.io/badge/Twitter-%23000000.svg?style=for-the-badge&logo=X&logoColor=white)](https://twitter.com/74lg0)
[![GitHub](https://img.shields.io/badge/GitHub-100000?style=for-the-badge&logo=github&logoColor=white)](https://github.com/74lg0)
[![TikTok](https://img.shields.io/badge/TikTok-000000?style=for-the-badge&logo=tiktok&logoColor=white)](https://tiktok.com/@74lg0)
[![Reddit](https://img.shields.io/badge/Reddit-FF4500?style=for-the-badge&logo=reddit&logoColor=white)](https://www.reddit.com/user/Reddebit-)

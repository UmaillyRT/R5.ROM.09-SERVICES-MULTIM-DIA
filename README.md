# 🎥 Build Twitch Like - Serveur de Streaming RTMP/HLS

**Auteur :** Mailly Ulrick  
**Contexte :** BUT3 R5.ROM.09 Services Multimédia - IUT La Réunion  

Ce projet met en œuvre une plateforme de streaming vidéo en direct "Twitch-like". L'objectif est de simuler une infrastructure complète de diffusion : capture d'un flux vidéo, encodage, distribution via RTMP/HLS et lecture sur une interface web.

---

## 🏗️ Architecture

L'infrastructure est divisée en trois serveurs distincts pour isoler les rôles (Capture, Distribution, Diffusion) :

1.  **Serveur Média (Source)** - `10.134.200.20`
    * *Rôle :* Simule le streamer. Capture et encode la vidéo brute avec FFmpeg.
    * *Logiciel :* FFmpeg.
2.  **Serveur de Streaming (Distribution)** - `10.134.200.10`
    * *Rôle :* Cœur du système. Reçoit le flux RTMP, le convertit en segments HLS (.m3u8/.ts) et le distribue.
    * *Logiciels :* Nginx + module RTMP.
3.  **Serveur Web (Client)** - `10.134.200.30`
    * *Rôle :* Héberge l'interface utilisateur (Front-end) pour lire le flux.
    * *Logiciels :* Serveur Web (Apache/Nginx) + Video.js.

---

## 🚀 Prérequis

* **OS :** Debian / Ubuntu
* **Paquets nécessaires :**
    * `nginx` et `libnginx-mod-rtmp` (Serveur de streaming)
    * `ffmpeg` (Serveur média)
    * `ufw` (Configuration du pare-feu)

---

## 🛠️ Installation et Configuration

### Étape 1 : Serveur de Streaming (10.134.200.10)

Ce serveur réceptionne le flux sur le port 1935 (RTMP) et le sert sur le port 80 (HTTP).

1.  **Installation :**
    ```bash
    sudo apt update
    sudo apt install nginx libnginx-mod-rtmp -y
    ```

2.  **Configuration Nginx (`/etc/nginx/nginx.conf`) :**
    Ajoutez/Modifiez les blocs suivants :

    ```nginx
    # Bloc RTMP : Réception et Encodage
    rtmp {
        server {
            listen 1935;
            chunk_size 4096;

            application live {
                live on;
                record off;
                
                # SÉCURITÉ : Autoriser uniquement le Serveur Média
                allow publish 10.134.200.20;
                deny publish all;

                # Conversion HLS
                hls on;
                hls_path /var/www/html/hls;
                hls_fragment 2s;         # Segments courts pour réduire la latence
                hls_playlist_length 10s;
            }
        }
    }

    # Bloc HTTP : Distribution Web
    http {
        include /etc/nginx/mime.types;
        server {
            listen 80;
            
            location /hls {
                # Types MIME HLS (essentiel pour les navigateurs)
                types {
                    application/vnd.apple.mpegurl m3u8;
                    video/mp2t ts;
                }
                # CORS pour autoriser le lecteur externe
                add_header 'Access-Control-Allow-Origin' '*' always;
                add_header 'Cache-Control' 'no-cache';
                root /var/www/html;
            }
        }
    }
    ```

3.  **Pare-feu :**
    Ouvrez les ports 80, 443 et 1935.

---

### Étape 2 : Serveur Média (10.134.200.20)

Ce serveur envoie le flux vidéo (simulation d'une caméra via un fichier vidéo en boucle).

1.  **Installation :**
    ```bash
    sudo apt install ffmpeg -y
    ```

2.  **Lancer le stream :**
    Utilisez cette commande pour lire `ma_video.mp4` et l'envoyer au serveur de streaming :

    ```bash
    ffmpeg -re -stream_loop -1 -i ma_video.mp4 \
    -c:v libx264 -preset veryfast -b:v 3000k -maxrate 3000k -bufsize 6000k \
    -pix_fmt yuv420p -g 50 -c:a aac -b:a 128k -ar 44100 \
    -f flv rtmp://10.134.200.10/live/stream_key
    ```
    * `-re` : Lecture en temps réel.
    * `-stream_loop -1` : Lecture en boucle infinie.
    * `rtmp://...` : Destination du flux.

---

### Étape 3 : Serveur Web (10.134.200.30)

Interface front-end utilisant **Video.js**.

1.  **Code HTML (`index.html`) :**

    ```html
    <!DOCTYPE html>
    <html>
    <head>
        <link href="[https://vjs.zencdn.net/7.11.4/video-js.css](https://vjs.zencdn.net/7.11.4/video-js.css)" rel="stylesheet" />
    </head>
    <body>
        <h1>Mon Stream Build Twitch Like</h1>
        <video id="my-video" class="video-js" controls autoplay width="960" height="540">
            <source src="[http://10.134.200.10/hls/stream_key.m3u8](http://10.134.200.10/hls/stream_key.m3u8)" type="application/x-mpegURL">
        </video>
        <script src="[https://vjs.zencdn.net/7.11.4/video.min.js](https://vjs.zencdn.net/7.11.4/video.min.js)"></script>
    </body>
    </html>
    ```

---

## ⚙️ Optimisation et Sécurité

### Qualité de Service (QoS)
* **Réduction de la latence :** `hls_fragment` réglé à **2s** et `hls_playlist_length` à **10s**.
* **Priorisation réseau :** Marquage des paquets IP avec `ip_tos` (DSCP EF) sur Nginx pour prioriser le flux vidéo.

### Sécurité
* **Restriction IP :** Le serveur de streaming rejette tout flux ne provenant pas de `10.134.200.20` (`allow publish`).
* **HTTPS :** Configuration SSL/TLS sur le port 443 pour chiffrer les échanges avec le client web.

## 🔧 Résolution de problèmes courants

* **Erreur "Broken Pipe" (FFmpeg) :** Vérifiez que l'IP du serveur média est bien autorisée dans le bloc `rtmp` de Nginx.
* **Erreur "Format not supported" (Navigateur) :** Assurez-vous que les types MIME (`application/vnd.apple.mpegurl` et `video/mp2t`) sont bien ajoutés dans la configuration `http` de Nginx.

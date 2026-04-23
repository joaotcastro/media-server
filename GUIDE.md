# Guia de Configuração - Stack de Media

## Novos Serviços Instalados

### Jackett (Indexador de Torrents)
- **URL:** http://192.168.1.194:9117
- **Função:** Agrega trackers de torrents numa API unificada

### Sonarr (Gestão de Séries)
- **URL:** http://192.168.1.194:8989
- **Função:** Procura, descarrega e organiza séries automaticamente

### Radarr (Gestão de Filmes)
- **URL:** http://192.168.1.194:7878
- **Função:** Procura, descarrega e organiza filmes automaticamente

---

## Como Funciona o Fluxo

```
Sonarr/Radarr → Jackett → qBittorrent → Pasta TV/Movies
     ↑                                              ↓
     └────── Monitoriza e organiza ←───────────────┘
                              ↓
                    Jellyfin/Stremio (Playback)
```

1. **Sonarr/Radarr:** Adicionas uma série/filme
2. **Jackett:** Procura em trackers por torrents
3. **qBittorrent:** Descarrega o torrent
4. **Sonarr/Radarr:** Renomeia e organiza os ficheiros
5. **Jellyfin/Stremio:** Lê as pastas e mostra o conteúdo

---

## Configuração Passo a Passo

### 1. Jackett
1. Vai a http://192.168.1.194:9117
2. Adiciona os trackers/indexers que queres usar
3. Copia a API Key (no topo da página)

### 2. Sonarr (Séries)
1. Vai a http://192.168.1.194:8989
2. Settings → Media Management
   - Root Folder: `/tv/`
3. Settings → Download Clients → Add
   - Nome: qBittorrent
   - Host: qbittorrent
   - Port: 8080
   - Username: admin
   - Password: (a que definiste)
4. Settings → Indexers → Add
   - Escolhe "Torznab"
   - Name: Jackett
   - URL: http://jackett:9117/api/v2.0/indexers/all/results/torznab
   - API Key: (copia do Jackett)

### 3. Radarr (Filmes)
1. Vai a http://192.168.1.194:7878
2. Configuração similar ao Sonarr mas para filmes
3. Root Folder: `/movies/`

### 4. Jellyfin
1. Vai a http://192.168.1.194:8096
2. Configura bibliotecas:
   - TV Shows: `/data/tvshows`
   - Movies: `/data/movies`

### 5. Stremio
1. Vai a http://192.168.1.194:11470
2. Instala addons para torrents (ex: Juan Carlos 2)
3. Ou usa a pasta local como biblioteca

---

## URLs de Acesso

| Serviço | URL | Descrição |
|---------|-----|-----------|
| Landing Page | http://192.168.1.194/ | Dashboard principal |
| Jackett | http://192.168.1.194:9117 | Procura de torrents |
| Sonarr | http://192.168.1.194:8989 | Gestão de séries |
| Radarr | http://192.168.1.194:7878 | Gestão de filmes |
| qBittorrent | http://192.168.1.194:8080 | Download de torrents |
| Jellyfin | http://192.168.1.194:8096 | Media player |
| Stremio | http://192.168.1.194:11470 | Streaming |
| Nextcloud | http://192.168.1.194:8081 | Nuvem |
| OpenWebUI | http://192.168.1.194:8082 | Chat com LLMs |
| Odoo | http://192.168.1.194/odoo/ | ERP |

---

*Configuração feita em 2026-04-22*

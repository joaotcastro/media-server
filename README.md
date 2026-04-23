# Media Server Stack + AI Tools

## AI Tools Incorporados (Hermes Agent + Cline)

### Token Tracker
- **Ficheiro:** `~/.openclaw/workspace/scripts/token_tracker.py`
- **Função:** Tracking de tokens e custos por sessão/dia
- **Uso:** `python ~/.openclaw/workspace/scripts/token_tracker.py session`

### Context Compressor
- **Ficheiro:** `~/.openclaw/workspace/scripts/context_compressor.py`
- **Função:** Compressão automática de conversas longas
- **Uso:** Integrar em skills com `ConversationManager()`

### Safety Guard
- **Ficheiro:** `~/.openclaw/workspace/scripts/safety_guard.py`
- **Função:** Deteção de comandos perigosos
- **Uso:** Verificar antes de executar `rm -rf`, `dd`, etc.

### Plan/Act Mode
- **Ficheiro:** `~/.openclaw/workspace/scripts/plan_act_mode.py`
- **Função:** Alternar entre modo planeamento e execução
- **Comandos:** `/plan`, `/act`, `/toggle`, `/status`

---

## Serviços

### Nextcloud
**URL:** http://192.168.1.194:8081
**Login:** admin / nextcloud_admin_pass
⚠️ **ALTERA A PASSWORD NO PRIMEIRO LOGIN!**

Database: PostgreSQL 16 + Redis cache
Dados persistentes em: ./nextcloud/

**Diretório Principal (Vault):**
- Disco D: montado em `/vault/nextcloud` dentro do container
- Path host: `/media/joao/Vault` → `/mnt/vault/nextcloud` (bind mount)
- Tamanho: ~2.8TB
- Permissões: www-data:www-data (UID 33)

---

**OpenWebUI** (Chat com LLMs)
- **URL:** http://192.168.1.194:8082
- **Descrição:** Interface web para interagir com LLMs via Ollama
- **Porta:** 8082
- **Conexão:** Ollama em http://host.docker.internal:11434

**Jackett** (Indexador de Torrents)
- **URL:** http://192.168.1.194:9117
- **Descrição:** Agrega trackers numa API unificada
- **Porta:** 9117

**Sonarr** (Gestão de Séries)
- **URL:** http://192.168.1.194:8989
- **Descrição:** Procura, descarrega e organiza séries automaticamente
- **Porta:** 8989
- **Root folder:** ./tv

**Radarr** (Gestão de Filmes)
- **URL:** http://192.168.1.194:7878
- **Descrição:** Procura, descarrega e organiza filmes automaticamente
- **Porta:** 7878
- **Root folder:** ./movies

---

### qBittorrent (Torrents)
- **Web UI:** http://localhost:8080
- **Username:** admin
- **Password:** cRu5xWH2f (alterar no primeiro login!)
- **Porta torrent:** 6881 (TCP+UDP)
- **Config:** ./config/qbittorrent
- **Downloads:** ./downloads

### Stremio Server
- **URL:** http://localhost:11470
- **URL local:** http://localhost:12470
- **Config:** ./config/stremio-server

### Jellyfin (Media Server)
- **URL:** http://localhost:8096
- **Setup:** Configurar na primeira visita
- **Filmes:** ./movies
- **Séries:** ./tv
- **Config:** ./config/jellyfin

## VNC (Screen Sharing)
- **Porta:** 5900
- **Password:** Guardada em ~/.vnc/passwd (gerada automaticamente)
- **IP local:** 192.168.1.194
- **Serviço:** sudo systemctl start/stop/restart x11vnc
- **Arranque automático:** Sim (via systemd)

Conectar com qualquer cliente VNC (RealVNC, TightVNC, TigerVNC, etc.)

---

## Nextcloud
- **URL:** http://192.168.1.194:8081
- **Login:** admin / nextcloud_admin_pass
- **Database:** PostgreSQL 16
- **Cache:** Redis
- **Data:** ./nextcloud

---

## Cloudflare Tunnel
- **Status:** Instalado, aguardando autenticação
- **Domínio:** permanganato.pt
- **Comando:** `cloudflared tunnel login`
- **Serviço:** `sudo systemctl status cloudflared`

### Setup
1. Correr: `cloudflared tunnel login`
2. Abrir o URL no browser e autenticar
3. Correr: `bash /tmp/setup-cloudflare-tunnel.sh`

### URLs (após configuração)
- https://permanganato.pt - Dashboard
- https://nextcloud.permanganato.pt - Nextcloud
- https://qbittorrent.permanganato.pt - qBittorrent
- https://jellyfin.permanganato.pt - Jellyfin
- https://stremio.permanganato.pt - Stremio

---

## Acesso Local (SEM Cloudflare)
- **Landing Page:** http://192.168.1.194/
- **Nextcloud:** http://192.168.1.194/nextcloud/
- **qBittorrent:** http://192.168.1.194/qbittorrent/
- **Jellyfin:** http://192.168.1.194/jellyfin/
- **Stremio:** http://192.168.1.194/stremio/
- **Odoo:** http://192.168.1.194/odoo/

### Landing Page
- **Local:** `/var/www/permanganato/`
- **Porta:** 80 (nginx)
- **Build:** React + Vite + Tailwind

### Para Acesso Externo
Sem Cloudflare Tunnel, tens 3 opções:

**1. IP Público + Port Forwarding**
- Abre porta 80 (e 443 para SSL) no teu router
- Aponta para 192.168.1.194
- Se IP é dinâmico, usa DuckDNS ou No-IP

**2. Tailscale (Mesh VPN)**
- `curl -fsSL https://tailscale.com/install.sh | sh`
- Cria rede privada entre dispositivos
- Acesso seguro sem abrir portas

**3. ZeroTier**
- Similar ao Tailscale
- Rede virtual privada

---

## VNC (Screen Sharing) - DESATIVADO
Usa NoMachine ou RustDesk (já instalados)

---

## VAC (Virtual Audio Cable)

Sinks criados:
- `VAC_ScreenShare` - Áudio para screen sharing
- `VAC_GameAudio` - Áudio de jogos/aplicações
- `VAC_Music` - Áudio de música

### Comandos úteis

```bash
# Ver sinks
pactl list short sinks | grep VAC

# Mudar aplicação para VAC
pactl move-sink-input <ID> VAC_ScreenShare

# Ver inputs
pactl list sink-inputs
```

### Arranque automático
O script `setup-vac.sh` corre no login via `~/.config/autostart/vac-setup.desktop`.

## Gestão Docker

```bash
cd ~/media-server

# Ver logs
sudo docker logs qbittorrent
sudo docker logs stremio-server
sudo docker logs jellyfin

# Parar tudo
sudo docker compose down

# Reiniciar
sudo docker compose restart

# Atualizar imagens
sudo docker compose pull && sudo docker compose up -d
```

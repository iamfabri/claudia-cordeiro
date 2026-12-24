# Claudia Cordeiro Oficial

[Português](#português) · [English](#english)

## Português

Página do canal [Claudia Cordeiro Oficial](https://www.youtube.com/@claudiacordeirooficial3172) no YouTube: quem é a Claudia, os temas do canal, os vídeos recentes e os Shorts.

**No ar:** https://iamfabri.com/claudia-cordeiro/

### Como funciona

- HTML, CSS e JavaScript puros, sem instalar pacotes.
- A página lê a lista de vídeos em `data/channel-data.json`.
- `update_videos.py` atualiza essa lista com o feed público do canal, sem chave de API.
- Um GitHub Action roda esse script a cada 6 horas e só salva quando há vídeo novo ou número diferente.

### Rodar no computador

Precisa de Python 3.

```
python server.py
```

Depois, abra http://localhost:8080. Para usar outra porta: `python server.py 9000`.

### Arquivos

| Arquivo | O que faz |
|---|---|
| `index.html` | Texto e estrutura da página |
| `styles.css` | Visual, do celular pequeno ao monitor grande |
| `script.js` | Menu, vídeos e janela de reprodução |
| `update_videos.py` | Atualiza a lista de vídeos |
| `server.py` | Servidor local, só para testar |

### Direitos

Todos os direitos reservados à Claudia Cordeiro. Veja [LICENSE](LICENSE).

Site feito por [Fabri](https://iamfabri.com).

## English

The page of the YouTube channel [Claudia Cordeiro Oficial](https://www.youtube.com/@claudiacordeirooficial3172): who Claudia is, what the channel is about, recent videos and Shorts. The site is in Portuguese, the language of its audience.

**Live:** https://iamfabri.com/claudia-cordeiro/

### How it works

- Plain HTML, CSS and JavaScript, with no packages to install.
- The page reads the video list from `data/channel-data.json`.
- `update_videos.py` refreshes that list from the channel's public feed, with no API key.
- A GitHub Action runs the script every 6 hours and commits only when something changed.

### Run it locally

You need Python 3.

```
python server.py
```

Then open http://localhost:8080. To use another port: `python server.py 9000`.

### Files

| File | What it does |
|---|---|
| `index.html` | Text and page structure |
| `styles.css` | Looks, from small phones to large monitors |
| `script.js` | Menu, videos and player window |
| `update_videos.py` | Refreshes the video list |
| `server.py` | Local server, for testing only |

### Rights

All rights reserved by Claudia Cordeiro. See [LICENSE](LICENSE).

Site made by [Fabri](https://iamfabri.com).

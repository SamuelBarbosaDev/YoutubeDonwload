# YoutubeDonwload

## Descrição
O projeto **YoutubeDownload** tem como objetivo baixar áudio e vídeos do YouTube. Ele é composto por quatro arquivos principais: `videos.py`, `audio.py`, `etl.txt` e `main.py`.

## Requisitos
- Python 3.x
- pytube
- pandas
- jq
- yt-dlp

## Instalação
Para instalar as dependências necessárias, execute:
```bash
pip install -r requirements.tx
```

## Uso
### Download de Vídeos
`videos.py`

Este script é responsável por baixar vídeos do YouTube na maior resolução disponível.

**Descrição**

O script `videos.py` utiliza a biblioteca `pytube` para baixar vídeos do YouTube. Ele cria um objeto YouTube com a URL do vídeo, seleciona a stream de vídeo de maior resolução disponível e faz o download para o caminho especificado.
Funções

- `download_video(url, output_path=".")`: Baixa o vídeo da URL fornecida para o caminho especificado.

**Exemplo de Uso**

Para baixar um vídeo, basta chamar a função `download_video` com a URL do vídeo e o caminho onde deseja salvar o arquivo:

### Download de Áudios
`audio.py`

Este script é responsável por baixar áudios do YouTube e convertê-los para o formato MP3.

**Descrição**

O script `audio.py` utiliza a biblioteca `pytube` para baixar áudios do YouTube. Ele cria um objeto YouTube com a URL do vídeo, seleciona a stream de áudio de maior resolução disponível e faz o download para o caminho especificado. Após o download, o arquivo é renomeado para o formato MP3.
Funções

- `download_audio(url, output_path=".")`: Baixa o áudio da URL fornecida para o caminho especificado e converte para MP3.

**Exemplo de Uso**

Para baixar um áudio, basta chamar a função `download_audio` com a URL do vídeo e o caminho onde deseja salvar o arquivo:

### Extração de Dados
`etl.txt`

Este arquivo contém um comando para extrair dados de uma playlist do YouTube e salvá-los em um arquivo CSV.
Código

```bash
yt-dlp -j --flat-playlist https://www.youtube.com/@MarcoBatalha | jq -r '[.title,.url,.view_count] | @csv' > marco_batalha.csv
```

**Descrição**

O comando no arquivo `etl.txt` utiliza `yt-dlp` para extrair informações de uma playlist do YouTube e `jq` para formatar os dados em CSV. As informações extraídas incluem o título do vídeo, a URL e a contagem de visualizações.

**Exemplo de Uso**

Para executar o comando, basta rodar o seguinte no terminal:

```bash
yt-dlp -j --flat-playlist https://www.youtube.com/@MarcoBatalha | jq -r '[.title,.url,.view_count] | @csv' > marco_batalha.csv
```

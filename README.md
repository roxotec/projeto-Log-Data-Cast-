# Log Data Cast
Podcast sobre logística, dados e inteligência artificial. Episódio 01: A inteligência artificial na logística.

![Capa](assets/capa.svg)

[Ouvir MP3](audio/episodio-01.mp3) | [Roteiro](roteiro/episodio-01.txt) | [Prompts](prompts/prompts.md) | [Player HTML](index.html)

## Produção
Roteiro original desenvolvido com ChatGPT. A versão entregue foi narrada com eSpeak (voz sintética local, não neural) e editada automaticamente com FFmpeg: filtros, normalização e pausas. O código oferece geração neural opcional via Edge TTS, que requer internet e não foi testada nesta entrega. Não há música de terceiros nem banco de dados. A capa SVG é editável e importável no Figma; não existe template hospedado.

## Executar no VS Code
Instale Python e FFmpeg e abra a pasta do projeto. No PowerShell:
```powershell
python -m venv .venv
.venv\Scripts\python.exe -m pip install -r requirements.txt
.venv\Scripts\python.exe src/gerar.py --voz neural
```
Para a versão local, instale eSpeak no PATH e execute `python src/gerar.py --voz local`. Para ouvir o arquivo já pronto, abra `index.html` no navegador.

## Ferramentas
- [ChatGPT](https://chatgpt.com/)
- [eSpeak](https://espeak.sourceforge.net/)
- [Edge TTS](https://github.com/rany2/edge-tts)
- [FFmpeg](https://ffmpeg.org/)
- [Figma](https://www.figma.com/)
- [Audacity](https://www.audacityteam.org/) (opcional)
- [GitHub](https://github.com/)

## Autor
Ederson Galdino da Silva. Projeto educacional de portfólio. Exemplos hipotéticos, sem dados empresariais reais.

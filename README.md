# Forja Laser Studio

Ferramenta web gratuita para preparar artes de **gravação e corte a laser** — direto no navegador, sem instalar nada.

**Acesse:** https://luizacacio.github.io/forja-laser-studio/

![Mockup em escala de um copo térmico com arte 360°](docs/mockup.png)

## Recursos

- **Vetorização** — transforma imagens em vetor fechado (SVG e DXF) pronto para LightBurn/LaserGRBL, em preto e branco ou por camadas de cor.
- **Fotogravação** — dithering Jarvis, Floyd–Steinberg, Atkinson, Stucki, Bayer, halftone, hachuras e pontilhismo, com PNG já marcado com o DPI certo.
- **Remover fundo** — por IA (roda no navegador) ou por cor a partir das bordas.
- **Gerador de nomes** — 30 fontes cursivas e de destaque para mostrar ao cliente e vetorizar.
- **Mockup em escala real** — copos, canecas, garrafas, facas, chaveiros, tábuas e placas com medidas em milímetros, área gravável, giro 360° e vista planificada. Exporta um gabarito 1:1 com a circunferência certa para o rotativo.
- **Assistente IA** — ajusta a vetorização e a fotogravação sozinho, sugere tamanho e posição da arte, cria artes em SVG e responde dúvidas de parâmetros de laser.
- **Meus projetos** — salva imagem, ajustes e mockup para continuar depois.
- **Funciona como aplicativo** — pode ser instalado no computador ou celular e funciona offline depois da primeira visita.

## Motor de IA

Em **Configurações → Motor de IA** cada pessoa escolhe o próprio motor:

| Opção | Exemplos | Observação |
|---|---|---|
| API externa | OpenAI, Anthropic (Claude), Google Gemini, OpenRouter, qualquer API compatível com OpenAI | Usa a sua chave, guardada só no seu navegador e enviada direto ao provedor. |
| IA local | Ollama, LM Studio, llama.cpp | Grátis e sem internet. Modelos leves que rodam até só no processador: `qwen3-vl:4b`, `qwen3-vl:2b`, `gemma3:4b`. |

Para usar o **Ollama** com a versão online, defina a variável de ambiente `OLLAMA_ORIGINS` com o endereço do site (ou `*`) e reinicie o Ollama. No **LM Studio**, ative "Enable CORS" no servidor local.

## Privacidade

Tudo roda no navegador. Imagens, projetos e configurações ficam no seu dispositivo e não são enviados a nenhum servidor do site. Ao usar a IA, a imagem e o pedido vão direto para o provedor escolhido (ou para o seu computador, no caso da IA local).

![Tela de configurações do motor de IA](docs/configuracoes.png)

## Rodar ou hospedar

É um site estático (HTML, CSS e JavaScript em um único `index.html`, sem build):

```bash
git clone https://github.com/luizacacio/forja-laser-studio.git
cd forja-laser-studio
python3 -m http.server 8080   # abra http://localhost:8080
```

- **GitHub Pages:** já publicado a partir da branch `main`.
- **Apache / cPanel (HostGator etc.):** envie os arquivos para uma pasta do `public_html`. O `.htaccess` incluso força HTTPS e configura cache. Passo a passo em [`docs/HOSTGATOR.txt`](docs/HOSTGATOR.txt).

## Tecnologias

JavaScript puro, Canvas 2D, [ImageTracer.js](https://github.com/jankovicsandras/imagetracerjs) para vetorização, [@imgly/background-removal](https://github.com/imgly/background-removal-js) para remoção de fundo, Service Worker e IndexedDB.

---

### English

**Forja Laser Studio** is a free, browser-only toolkit for laser engraving and cutting: image vectorization (SVG/DXF), photo engraving dithering, background removal, a name/font generator, true-scale product mockups with 360° wrap for tumblers and bottles, and an AI assistant that works with your own API key (OpenAI, Anthropic, Gemini, OpenRouter) or a local model (Ollama, LM Studio). No backend — everything stays on your device. Installable as a PWA and works offline.

## Licença

[MIT](LICENSE) © 2026 Luiz Felipe Acacio de Souza

# Roteiros e thumbnails para vídeos de videogames

Solução do [Desafio Agentes IA da Rocketseat](https://docs-rocketseat.notion.site/Desafio-Agentes-IA-1a8395da577080138640ef299fa199a3). A partir de um tema, três agentes CrewAI entregam um roteiro para YouTube em português do Brasil, três thumbnails PNG e uma recomendação editorial.

| Agente | Entrega |
| --- | --- |
| Roteirista | Pesquisa na web via Serper e escreve o roteiro falado com tempos, fontes e sugestões para a edição. |
| Criador de thumbnails | Usa o roteiro para criar três direções visuais distintas. A aplicação envia cada uma ao modelo de imagem para renderizar o PNG correspondente. |
| Revisor | Revisa o roteiro e escolhe uma das três propostas com base na fidelidade ao conteúdo e na leitura em telas pequenas. A escolha é feita com base nas direções visuais, antes da renderização. |

## Executar

Requer Python 3.11 ou 3.12 e chaves da [OpenAI](https://platform.openai.com/api-keys) e do [Serper](https://serper.dev/). O projeto usa `gpt-4.1-mini` para texto e `gpt-image-1` para as imagens por padrão. Os serviços podem cobrar pelo uso.

```bash
python -m venv .venv
source .venv/bin/activate
python -m pip install -r requirements.txt
cp .env.example .env
```

No PowerShell, ative o ambiente com `.venv\Scripts\Activate.ps1` e copie a configuração com `Copy-Item .env.example .env`. Preencha as duas chaves no `.env` e execute:

```bash
python gerar.py "Melhores jogos de 2020"
```

Cada execução cria uma pasta própria dentro de `saidas/`. Abra `entrega.md` para ver o roteiro revisado, as fontes, as três imagens de 1280 × 720 e a justificativa da escolha. Use `--saida caminho` para mudar o diretório.

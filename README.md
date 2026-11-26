ï»¿# Treinador de Carisma

[![Treinador de Carisma](guia/assets/banner.jpg)](https://inematds.github.io/treinador-carisma/guia/)

**ê°Å¸â¡Â§ê°Å¸â¡Â· [PortuguêÂªs](README.md) êÂ· ê°Å¸â¡Âºê°Å¸â¡Â¸ [English](README.en.md) êÂ· ê°Å¸â¡Âªê°Å¸â¡Â¸ [EspaêÂ±ol](README.es.md)**

## O que êÂ©

O Treinador de Carisma êÂ© um app em que vocêÂª treina conversas com uma inteligêÂªncia artificial. Ela faz o papel de outra pessoa (um colega atrasado, um chefe exigente, alguêÂ©m num cafêÂ©), vocêÂª conversa e, no fim, um avaliador diz o que funcionou e dêÂ¡ uma êÂºnica correêÂ§êÂ£o para vocêÂª refazer a cena. Serve para quem quer se comunicar melhor no trabalho (modo Carisma) ou nos relacionamentos (modo Conquista). Abre direto no navegador, ou roda no seu PC com o Ollama ou com a sua assinatura do ChatGPT (Codex), do Claude ou do Gemini.

## ê°Å¸ââ Guia de uso

Guia completo (landing + passo a passo): **https://inematds.github.io/treinador-carisma/guia/**

**Usar agora (EdiêÂ§êÂ£o Nuvem):** https://inematds.github.io/treinador-carisma/treinar/
**Guia:** https://inematds.github.io/treinador-carisma/guia/

## Duas ediêÂ§êÂµes, um nêÂºcleo

| | EdiêÂ§êÂ£o Nuvem | EdiêÂ§êÂ£o Local |
|---|---|---|
| Como abre | link no navegador | `deploy/iniciar.sh` (ou `iniciar.bat`, ou `docker compose`) |
| IA | modelo no navegador (WebLLM), Ollama direto, OpenRouter (login), OpenAI/Anthropic (sua chave) | Ollama (sem API) ou **sua assinatura** Codex / Claude / Gemini, pelas CLIs logadas |
| Voz | voz do navegador | Whisper + Kokoro (voz feminina e masculina) ou Piper, locais |
| Conversa contêÂ­nua | sim (o microfone pausa enquanto o personagem fala) | sim, com interrupêÂ§êÂ£o: falar por cima corta o personagem |

## Rodar no seu PC

```bash
git clone https://github.com/inematds/treinador-carisma
cd treinador-carisma
deploy/iniciar.sh            # abre em http://127.0.0.1:8787
```
Requisitos: Python 3 e pelo menos um motor (Ollama com um modelo de 8B ou mais, ou o Codex/Claude CLI logado). Voz opcional: `TC_INSTALAR_VOZ=1 deploy/iniciar.sh` instala o faster-whisper, o Kokoro e o Piper (os modelos de voz baixam no primeiro uso).

## Desenvolver

```bash
cd app && npm install
npm test                 # testes do nêÂºcleo
npm run cenas            # valida as cenas YAML
npm run build            # gera ../treinar
npx playwright test      # fluxo completo com o motor de demonstraêÂ§êÂ£o
# mêÂ£os-livres com microfone falso, contra o gateway local:
E2E_GATEWAY=http://127.0.0.1:8787 npx playwright test --project maos-livres --project interrupcao
npx vite-node scripts/latencia.ts -- --gateway http://127.0.0.1:8787 --modelo qwen3:30b   # latêÂªncia da voz
npx vite-node scripts/calibrar.ts -- --gateway http://127.0.0.1:8787 --motor ollama --modelo qwen3:30b
cd ../gateway && python3 -m pytest -q
```

- Cenas novas: um YAML em `cenas/<modo>/<competencia>/` (formato em `CONTRATOS.md`).
- Prompts: `prompts/`.
- Rostos: `app/src/rostos/catalogo.ts`.
- Plano completo: `PLANO.md`.

## Fases

- **Fase 1 ê¢Åâ (1.0.0)**: base completa nas duas ediêÂ§êÂµes ê¢â¬â dois modos, 4 treinadores, 16 cenas, avaliador calibrado, texto e voz em turnos.
- **Fase 2 ê¢Åâ (1.1.0)**: conversa natural ê¢â¬â mêÂ£os-livres, resposta falada frase a frase, interrupêÂ§êÂ£o, pausa automêÂ¡tica, voz feminina local e mêÂ©tricas de fala. Cerca de 1,3 s do fim da sua fala êÂ  voz do personagem no Ollama local (sem contar o instante de silêÂªncio que marca o fim da sua vez).
- **Fase 3 (roadmap)**: rosto ê¢â¬â avatar 3D com a boca sincronizada êÂ  fala; voz e rosto prêÂ³prios por personagem.
- **Fase 4 (roadmap)**: avatar em tempo real ê¢â¬â rosto realista falando ao vivo (serviêÂ§o de avatar na Nuvem, ou modelo na placa de vêÂ­deo na EdiêÂ§êÂ£o Local).

## LicenêÂ§a

MIT: copie, ajuste e, se quiser, venda. Os rostos sêÂ£o SVG gerados por cêÂ³digo, sem imagem de terceiros.

---

Projeto  - ARCKHÉe
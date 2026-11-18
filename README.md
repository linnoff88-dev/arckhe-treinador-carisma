# Treinador de Carisma

[![Treinador de Carisma](guia/assets/banner.jpg)](https://inematds.github.io/treinador-carisma/guia/)

**ðŸ‡§ðŸ‡· [PortuguÃªs](README.md) Â· ðŸ‡ºðŸ‡¸ [English](README.en.md) Â· ðŸ‡ªðŸ‡¸ [EspaÃ±ol](README.es.md)**

## O que Ã©

O Treinador de Carisma Ã© um app em que vocÃª treina conversas com uma inteligÃªncia artificial. Ela faz o papel de outra pessoa (um colega atrasado, um chefe exigente, alguÃ©m num cafÃ©), vocÃª conversa e, no fim, um avaliador diz o que funcionou e dÃ¡ uma Ãºnica correÃ§Ã£o para vocÃª refazer a cena. Serve para quem quer se comunicar melhor no trabalho (modo Carisma) ou nos relacionamentos (modo Conquista). Abre direto no navegador, ou roda no seu PC com o Ollama ou com a sua assinatura do ChatGPT (Codex), do Claude ou do Gemini.

## ðŸ“– Guia de uso

Guia completo (landing + passo a passo): **https://inematds.github.io/treinador-carisma/guia/**

**Usar agora (EdiÃ§Ã£o Nuvem):** https://inematds.github.io/treinador-carisma/treinar/
**Guia:** https://inematds.github.io/treinador-carisma/guia/

## Duas ediÃ§Ãµes, um nÃºcleo

| | EdiÃ§Ã£o Nuvem | EdiÃ§Ã£o Local |
|---|---|---|
| Como abre | link no navegador | `deploy/iniciar.sh` (ou `iniciar.bat`, ou `docker compose`) |
| IA | modelo no navegador (WebLLM), Ollama direto, OpenRouter (login), OpenAI/Anthropic (sua chave) | Ollama (sem API) ou **sua assinatura** Codex / Claude / Gemini, pelas CLIs logadas |
| Voz | voz do navegador | Whisper + Kokoro (voz feminina e masculina) ou Piper, locais |
| Conversa contÃ­nua | sim (o microfone pausa enquanto o personagem fala) | sim, com interrupÃ§Ã£o: falar por cima corta o personagem |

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
npm test                 # testes do nÃºcleo
npm run cenas            # valida as cenas YAML
npm run build            # gera ../treinar
npx playwright test      # fluxo completo com o motor de demonstraÃ§Ã£o
# mÃ£os-livres com microfone falso, contra o gateway local:
E2E_GATEWAY=http://127.0.0.1:8787 npx playwright test --project maos-livres --project interrupcao
npx vite-node scripts/latencia.ts -- --gateway http://127.0.0.1:8787 --modelo qwen3:30b   # latÃªncia da voz
npx vite-node scripts/calibrar.ts -- --gateway http://127.0.0.1:8787 --motor ollama --modelo qwen3:30b
cd ../gateway && python3 -m pytest -q
```

- Cenas novas: um YAML em `cenas/<modo>/<competencia>/` (formato em `CONTRATOS.md`).
- Prompts: `prompts/`.
- Rostos: `app/src/rostos/catalogo.ts`.
- Plano completo: `PLANO.md`.

## Fases

- **Fase 1 âœ“ (1.0.0)**: base completa nas duas ediÃ§Ãµes â€” dois modos, 4 treinadores, 16 cenas, avaliador calibrado, texto e voz em turnos.
- **Fase 2 âœ“ (1.1.0)**: conversa natural â€” mÃ£os-livres, resposta falada frase a frase, interrupÃ§Ã£o, pausa automÃ¡tica, voz feminina local e mÃ©tricas de fala. Cerca de 1,3 s do fim da sua fala Ã  voz do personagem no Ollama local (sem contar o instante de silÃªncio que marca o fim da sua vez).
- **Fase 3 (roadmap)**: rosto â€” avatar 3D com a boca sincronizada Ã  fala; voz e rosto prÃ³prios por personagem.
- **Fase 4 (roadmap)**: avatar em tempo real â€” rosto realista falando ao vivo (serviÃ§o de avatar na Nuvem, ou modelo na placa de vÃ­deo na EdiÃ§Ã£o Local).

## LicenÃ§a

MIT: copie, ajuste e, se quiser, venda. Os rostos sÃ£o SVG gerados por cÃ³digo, sem imagem de terceiros.

---

Projeto adaptado da comunidade INEMA TDS - Marca Arckhe
# Play Atlas · ARA 5199

![demo](assets/demo.gif)

[English](README.md) · [Português](README.pt-BR.md) · [Español](README.es.md)

[![CI](https://github.com/allyxzs/ara5199/actions/workflows/ci.yml/badge.svg)](https://github.com/allyxzs/ara5199/actions/workflows/ci.yml)

<img src="assets/logo.svg" width="84" align="right" alt="Play Atlas logo">

**Hub ara5199 Play Atlas: catálogo trilíngue dos 99 agents da família 51xx com busca e filtros por tema e papel.** Crystal, local-first, trilingual (EN/PT/ES).

## O que faz

Hub ara5199 Play Atlas: catálogo trilíngue dos 99 agents da família 51xx com busca e filtros por tema e papel. A demo é offline e determinística: mesma entrada, mesma saída, sempre.

- Busque por número, nome, tema ou papel em qualquer dos três idiomas; os filtros combinam com a busca de texto.
- 20 temas x 5 papéis (Planejador, Organizador, Cronista, Guia, Curador), 99 agents ara5100-ara5198 mais este hub.
- Progresso é informação, não pressão: uma semana de jogo mais lenta é dado para o plano, e o descanso de mãos, olhos e costas vem antes da pressa para o prazo.
- Tudo fica neste aparelho: exporte um backup JSON local sob seu controle; nada sobre seus saves, notas, referências ou você é enviado a lugar nenhum.

![Screenshot](assets/print.png)

## Como rodar

Você precisa de [Crystal](https://crystal-lang.org/install/) 1.10+ (sem shards, só stdlib).

```sh
make demo     # deterministic demo
make serve    # web UI + API
make check    # format, specs, demo, chart diff, build
```

Depois abra <http://127.0.0.1:51990> — EN por padrão, PT/ES no seletor (preferência salva).

## Exemplo real (demo determinística)

Entradas (veja `exemplo/entrada.json`):

- **Agents no catálogo** = `99.0`
- **Agents catalogados** = `99.0`
- **Agents revisados por passada** = `20.0`
- **Passadas de revisão planejadas** = `5.0`

Saídas:

- **Agents ainda por catalogar**: `0.0`
- **Necessário por passada**: `0.0`
- **Projeção de catalogados**: `99.0`
- **Percentual catalogado (%)**: `100.0`

```console
$ ./bin/ara5199 demo
Play Atlas
{"agent": "ara5199", "name": "Play Atlas", "inputs": [99.0, 99.0, 20.0, 5.0], "result": [0.0, 0.0, 99.0, 100.0]}
$ ./bin/ara5199 calculate 99.0 99.0 20.0 5.0 1
```

![Número principal por ritmo](assets/grafico.svg)

## API

| Route | Description |
|---|---|
| `GET /` | Interface web trilíngue |
| `GET /api/health` | `{"ok":true,"agent":"ara5199","port":51990}` |
| `GET /api/demo` | Demo determinística em JSON |
| `POST /api/calculate` | `{"a":..,"b":..,"c":..,"d":..,"variant":1}` → result JSON |

## Arquitetura

Programa Crystal único: núcleo de cálculo puro, CLI e `HTTP::Server` da stdlib ligado só em `127.0.0.1`. A página trilíngue (EN padrão, PT, ES, preferência salva em `localStorage`) vai embutida no binário; a mesma fórmula roda no navegador, na CLI e em `POST /api/calculate`, e os specs prendem os três aos mesmos números.

## Privacidade

Local e privado: sem conta, sem nuvem, sem telemetria, sem requisições externas. Suas páginas, cenas e notas nunca saem desta máquina; exportar e importar são arquivos JSON locais sob seu controle.

## Limites honestos

Ferramenta educativa e local: sem contas, sem rastreamento, nada sai deste aparelho. Sem apostas e sem dinheiro real: registros, rankings e recordes pessoais são só notas de jogo. Conteúdo de jogos protegidos só como referência breve; jogue e compartilhe só o que é seu ou licenciado para você. 20 temas x 5 papéis (Planejador, Organizador, Cronista, Guia, Curador), 99 agents ara5100-ara5198 mais este hub.

## Testes

`make check` roda `crystal tool format --check`, `crystal spec` (matemática do núcleo com caso conferido à mão, fator de ritmo, validação, limites educativos nos três idiomas, export/import local, página trilíngue, exemplo de acessibilidade - link de pular, foco visível, aria-live, movimento reduzido, texto alternativo - READMEs ligados, gráfico determinístico), a demo, diff do gráfico e build limpo.

## Licença

MIT © 2026 allyxzs. Parte da família ARA (51xx · Videogames, Mundos Digitais & Play).

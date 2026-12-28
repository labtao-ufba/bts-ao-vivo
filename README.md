# BTS em movimento: painel de estimativas de maré, correntes e vento na Baía de Todos os Santos

[![DOI](https://zenodo.org/badge/DOI/10.5281/zenodo.25262901.svg)](https://doi.org/10.5281/zenodo.25262901)

Painel interativo da Baía de Todos os Santos e da costa de Salvador, Lauro de Freitas e Camaçari, com previsões públicas atualizadas automaticamente a cada 3 horas. LAB.TAO / ICTI-UFBA.

## Como publicar no GitHub Pages (uma vez só)

1. Crie um repositório na organização `labtao-ufba`, por exemplo `bts-ao-vivo`, e envie todos estes arquivos para ele, incluindo a pasta oculta `.github`.
2. Em **Settings → Pages**, escolha *Deploy from a branch*, branch `main`, pasta `/ (root)`.
3. Em **Settings → Actions → General → Workflow permissions**, marque *Read and write permissions*.
4. Em **Actions → Atualizar dados do mapa**, clique em *Run workflow* para gerar os primeiros dados reais.
5. O mapa fica em `https://labtao-ufba.github.io/bts-ao-vivo/`. Esse é o link para a bio.

Depois disso, o GitHub roda `scripts/atualizar.py` a cada 3 horas e grava `data/atual.json`. A página sempre lê esse arquivo.

## Arquivos

| Arquivo | O que é |
|---|---|
| `index.html` | A página (mapa, partículas, painéis, linha do tempo). |
| `base.webp` | Fundo do mapa (linha de costa OSM e limites IBGE). |
| `field.json` | Campo de corrente de maré da baía (modelo de enchimento LAB.TAO) e máscara de água. |
| `data/atual.json` | Dados do período: 1 dia antes até 3 dias à frente, de hora em hora. Nas coletas até 27/12/2026 15h19 UTC, o nível do mar e as correntes estão rotulados 30 min antes da hora certa; a Open-Meteo corrigiu a fonte em seguida. |
| `scripts/atualizar.py` | Baixa os dados da Open-Meteo. Sem dependências externas. `--exemplo` gera dados sintéticos. |
| `.github/workflows/atualizar.yml` | Agenda a atualização. |

## Fontes e limites

- **Maré e correntes:** Copernicus Marine / Météo-France SMOC (0,08°, cerca de 8 km), via Open-Meteo Marine API. Citar doi:10.48670/moi-00017 e doi:10.48670/moi-00016.
- **Vento a 10 m:** modelos globais (ECMWF, NOAA NCEP, DWD), via Open-Meteo.
- **Dentro da baía** não há corrente pública; o desenho vem do modelo de enchimento do LAB.TAO, escalado pela taxa de subida e descida da maré prevista.
- Uso da Open-Meteo gratuito apenas para fins não comerciais.
- Não é dado para navegação. Horários oficiais de maré: Tábuas de Marés da Marinha (DHN/CHM).
- Página produzida com apoio do Claude (Anthropic), sob supervisão do LAB.TAO.

## Como citar

Sena, A. L. S. *BTS em movimento: painel de estimativas de maré, correntes e vento na Baía de Todos os Santos*. LAB.TAO / ICTI-UFBA. Software. Zenodo. https://doi.org/10.5281/zenodo.25262901

Esse DOI aponta sempre para a versão mais recente; a v1.0.0 tem o DOI 10.5281/zenodo.25262902. Veja também `CITATION.cff` (botão *Cite this repository* no GitHub).

## Licença

- **Código** (`index.html`, `scripts/`, `.github/`): Apache License 2.0 — ver `LICENSE`.
- **Logotipos** do LAB.TAO e da UFBA (`img/`): marcas das respectivas instituições, **não** cobertas pela licença do código.
- **Dados** em `data/` e o fundo do mapa seguem os termos das fontes: Open-Meteo (uso não comercial, CC BY 4.0), Copernicus Marine, OpenStreetMap (ODbL) e IBGE.

# BTS em movimento

Painel de estimativas de maré, correntes e vento da Baía de Todos os Santos e da costa de Salvador, Lauro de Freitas e Camaçari.
Site: https://labtao-ufba.github.io/bts-ao-vivo/ (o nome do repositório continua `bts-ao-vivo`; o título público é "BTS em movimento"). DOI de todas as versões: 10.5281/zenodo.25262901.

## Arquivos

- `index.html`: página inteira (mapa em canvas com partículas, cartões, gráfico de maré com datas e horas de preamar e baixa-mar).
- `base.webp`: mapa base estilizado. `field.json`: grade do campo de escoamento da baía (modelo de enchimento) e máscaras. Gerados por scripts fora do repositório; não edite à mão.
- `scripts/atualizar.py`: baixa os dados e grava `data/atual.json` (`--exemplo` gera dados sintéticos sem internet).
- `data/atual.json`: última coleta. `data/arquivo/AAAA/MM/*.json.gz`: cada coleta desde 21/12/2026; as anteriores estão no histórico do git.
- `.github/workflows/atualizar.yml`: cron "17 */3 * * *".
- `CITATION.cff`, `LICENSE`, `README.md`.

## Modelo

Dentro da baía, o escoamento vem do modelo de enchimento ("modo de bombeamento", só continuidade). O potencial resolve ∇²φ = −1 na água da baía, com φ = 0 na fronteira oceânica; a velocidade é −∇φ, escalada por −dη/dt da maré prevista. Não há atrito, quantidade de movimento nem vazão de rios: diga isso sempre que o resultado for usado como dado. Fora da baía, as correntes do SMOC são interpoladas por inverso da distância.

## Correção de 30 minutos (SMOC)

A Open-Meteo rotula o nível do mar e as correntes do SMOC 30 min antes da hora do arquivo original do Copernicus Marine (o valor das 00h30 chega como 00h00). `data/atual.json` e `data/arquivo/` guardam os valores brutos, **sem** correção; quem usar esses arquivos precisa somar 30 min. A página corrige na exibição com a constante `ATRASO` em `index.html`. Se a Open-Meteo corrigir a fonte, `ATRASO` precisa virar 0. Vento e ondas não são alterados.

## Regras comuns (programa Costa em Movimento, LAB.TAO / ICTI-UFBA)

- Responda e escreva em português do Brasil. Coordenador: Prof. André Luis Sousa Sena (ORCID 0000-0001-8370-9987).
- O que se mostra é **previsão de modelo numérico, não medição**. Nunca chame de "ao vivo" ou "tempo real". O aviso "Previsão de modelos numéricos, não medição em tempo real. Não use para navegação." fica sempre visível na página.
- Acessibilidade: o coordenador é daltônico. Toda informação visual precisa estar codificada por forma, padrão, posição, textura ou rótulo, nunca só pela cor. Hoje: correntes em traço contínuo, vento em trilha pontilhada; setas, ▲/▼/◆ e rótulos de texto.
- Um robô (labtao-bot) faz commit em `data/` a cada 3 h. Antes de dar push, rode `git pull --rebase`. Não edite à mão nada dentro de `data/` e não apague arquivos de `data/arquivo/`: é a série histórica usada nos artigos de validação.
- O workflow precisa manter `permissions: contents: write`, porque a organização bloqueia a escrita padrão.
- Fontes via Open-Meteo (uso não comercial; dados CC BY 4.0): nível do mar e correntes Météo-France SMOC / Copernicus Marine (~0,08°), ondas MFWAM, vento e pressão ECMWF/NOAA/DWD. Mantenha os créditos das fontes e "Página produzida com apoio do Claude (Anthropic), sob supervisão do LAB.TAO".
- Código sob Apache-2.0. Os logos do LAB.TAO e da UFBA (`img/`) ficam fora da licença e não devem ser alterados nem recoloridos. O símbolo atual do LAB.TAO é o olho/íris sobre ondas.
- Mudança visível ao público (texto, título, recorte do mapa, nova versão, release) precisa de confirmação do coordenador antes do push. Release no GitHub gera nova versão no Zenodo automaticamente.
- Sem dependências pesadas: a página é HTML/JS estático em GitHub Pages (branch `main`, raiz); scripts em Python só com a biblioteca padrão.

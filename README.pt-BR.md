# Site_View: Gestor Agrícola Inteligente

[English](README.md) | **Português**

<img src="Logo_Gestor.png" alt="Logo do Gestor Agrícola Inteligente" width="160">

App Streamlit de arquivo único para registrar dados de lavoura por talhão e consultá-los em tabelas, gráficos e um mapa interativo. Cada registro traz cultura, solo, cobertura, irrigação, custo, produtividade, uma foto e os limites do talhão, e tudo fica armazenado em SQLite.

> **Status:** protótipo construído em agosto de 2025. A interface está em português.

## Visão geral

Você escolhe um de 100 talhões predefinidos ("Talhão 1" a "Talhão 100") e salva um registro para uma data e uma safra (A ou B). Salvar de novo o mesmo talhão, data e safra atualiza o registro existente (um upsert nessa chave). O app lê todos os registros de volta para uma tabela de histórico, gráficos comparativos, uma visão por talhão e um mapa.

## Principais funcionalidades

O app tem cinco abas:

- **Editar talhão.** Informe:
  - a data e a safra
  - a cultura (soja, milho, algodão ou nenhuma)
  - a textura do solo (areia, silte ou argila)
  - a cultura de cobertura (nove opções, entre elas braquiária, milheto e crotalária)
  - a opção de irrigação, com vazão horária (m³/h) e volume diário (rotulado "ml" na interface)
  - o custo de produção (R$/ha) e a produtividade (sacos/ha)
  - as coordenadas dos cantos sudoeste e nordeste
  - uma foto JPG/PNG
- **Visualização geral.** A tabela completa do histórico.
- **Análise comparativa.** Gráficos de barras de produtividade e custo de produção por cultura e safra, usando o registro mais recente de cada talhão e safra.
- **Visualizar talhão.** O registro mais recente do talhão, com métricas, detalhes de irrigação e solo e a foto armazenada.
- **Mapa.** Um mapa Folium com um retângulo por talhão, montado a partir dos dois cantos. Os talhões são coloridos pela cultura e têm pop-ups. Dá para alternar entre as camadas base OpenStreetMap e satélite.

## Stack

Python · Streamlit · SQLite (`sqlite3`) · pandas · Plotly Express · Folium + streamlit-folium · Pillow

## Estrutura do projeto

```
Site_View/
├── app.py            # o app inteiro: funções de banco, barra lateral, cinco abas
├── Logo_Gestor.png   # logo
└── requirements.txt
```

Na primeira execução, o app cria o arquivo de banco `fazenda_final.db` no diretório de trabalho. Ele não é versionado.

## Como executar

Use **Python 3.11 ou anterior.** O `pandas==2.0.3` fixado só publica wheels para CPython 3.8–3.11.

```bash
git clone https://github.com/anielloheronville/Site_View.git
cd Site_View
python -m venv .venv
source .venv/bin/activate          # Windows: .venv\Scripts\activate
```

Antes de instalar, edite o `requirements.txt` e troque `streamlit==1.30.0` por uma versão 1.40 ou posterior. O código chama `st.image(..., use_container_width=True)`, um parâmetro que o Streamlit 1.30.0 não tem, então a versão fixada falha ao montar a barra lateral. Depois rode:

```bash
pip install -r requirements.txt
streamlit run app.py               # http://localhost:8501
```

Não é preciso configurar variáveis de ambiente nem chaves de API.

## Dados

- **Nenhum dado incluído.** Tudo é informado pelo usuário e armazenado localmente em `fazenda_final.db`, com as fotos salvas como BLOBs.
- **Mapas base.** Tiles do OpenStreetMap (© colaboradores do OpenStreetMap, ODbL) e tiles de satélite do Google solicitados diretamente por uma URL de tiles.

## Limitações conhecidas

Cada item indica o que seria preciso para corrigi-lo.

- **As versões fixadas conflitam com o código.** O Streamlit precisa ser 1.40 ou posterior, e o `pandas==2.0.3` limita o Python à 3.11. Correção: atualizar as versões em conjunto e testá-las.
- **Logo da barra lateral quebrado.** A barra lateral carrega `Logo_Gestor.jpg` do GitHub, mas o arquivo versionado é `Logo_Gestor.png`. Correção: carregar o arquivo local.
- **Gráficos de "média" não mostram médias.** Os gráficos comparativos passam as linhas brutas ao `px.bar` sem agregá-las. Correção: agregar antes com `groupby(...).mean()`.
- **Escopo de um único usuário.**
  - A lista de talhões é fixa em 100 nomes.
  - Não há cadastro de fazendas ou talhões nem autenticação.
  - Os dados ficam em um único arquivo SQLite local.

  Correção: cadastro (CRUD) de fazendas e talhões, contas de usuário e um banco hospedado (por exemplo, PostgreSQL/PostGIS).
- **Geometria simples.** Cada talhão é um retângulo de latitude/longitude definido por dois cantos, e coordenadas 0,0 contam como "não informadas". Correção: limites em polígono (importação de GeoJSON ou shapefile).
- **Armazenamento de fotos.** As imagens ficam dentro do banco, o que o faz crescer rápido. Correção: armazenamento de objetos, guardando no banco apenas os caminhos.
- **Tiles de satélite.** O mapa chama diretamente o endpoint de tiles do Google. Correção: um provedor de imagens licenciado para uso em produção.

## Próximos passos

- Atualizar as versões, corrigir o caminho do logo e agregar os gráficos comparativos.
- Adicionar limites em polígono, exportação para CSV e um banco multiusuário.

## Veja também

[Gestor_Agronomico](https://github.com/anielloheronville/Gestor_Agronomico), um protótipo posterior de análise agrícola do mesmo autor.

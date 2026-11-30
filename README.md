# 🌎 Motor de Apuração & Publicação Automatizada 2º Turno (5.571 Municípios + Exterior)

[![Autor](https://img.shields.io/badge/Autor-Ayuri%20Reis-111111?style=for-the-badge&logo=github)](https://github.com/AyuriSReis)
[![FastAPI + Uvicorn](https://img.shields.io/badge/Server-FastAPI%20%2B%20Uvicorn-009688?style=for-the-badge&logo=fastapi&logoColor=white)](./servidor_remoto_2turno.py)
[![Python Concurrency](https://img.shields.io/badge/Concorr%C3%AAncia-ThreadPool%20(40%20Workers)-3776AB?style=for-the-badge&logo=python&logoColor=white)](./protocolo_2turno.py)
[![Google Sheets + Flourish](https://img.shields.io/badge/Automations-Google%20Sheets%20%2B%20Flourish-34A853?style=for-the-badge&logo=googlesheets&logoColor=white)](./publicador_sheets_2turno.py)
[![Docker](https://img.shields.io/badge/Deploy-Docker%20%2B%20Procfile-2496ED?style=for-the-badge&logo=docker&logoColor=white)](./Dockerfile)

Sistema de **Engenharia de Dados e Automação Editorial em Tempo Real** desenvolvido por **Ayuri Reis** para a cobertura do **2º Turno das Eleições Presidenciais e Estaduais de 2026** na **Central de Dados O POVO+**.

O motor realiza a varredura concorrente dos **5.571 municípios brasileiros** e das **localidades de votação no exterior (diáspora)** diretamente na API oficial do TSE (Pleito `6258`), processa recortes analíticos automáticos e sincroniza em tempo real as planilhas do **Google Sheets** e os mapas coropléticos do **Flourish**, além de servir um painel de controle e mapa TopoJSON via **FastAPI**.

---

## 🏗️ Arquitetura do Pipeline em Tempo Real

```mermaid
flowchart TD
    subgraph TSE_API["API Oficial de Divulgação do TSE (Eleição 6258)"]
        BR_MUN["5.571 Municípios Brasileiros (c0001 Presidente)"]
        EXT["Cidades e Países do Exterior (ZZ)"]
        GOV["Governadores no 2º Turno (UFs)"]
    end

    subgraph COLLECTORS["Camada de Coleta Concorrente (40 Workers + SQLite)"]
        COL_MUN["coletor_presidente_municipios_2turno.py"]
        COL_EXT["coletor_presidente_exterior_2turno.py"]
        COL_API["coletor_api_2turno.py"]
        DB[("SQLite (banco_apuracao.py / eleicoes_2turno.db)")]
    end

    subgraph ENGINE["Transformação & Recortes Analíticos (gerador_recortes_2turno.py)"]
        R1["Recorte 5 Regiões & 27 UFs"]
        R2["Recorte 27 Capitais (Comparativo 1º vs 2º Turno)"]
        R3["Recorte Mapa-Múndi & Cidades do Exterior"]
        R4["Tabelas de Tendência, Viradas e Margem (pp)"]
    end

    subgraph DELIVERY["Publicação & Visualização Automatizada"]
        SHEETS["publicador_sheets_2turno.py (Google Sheets API Sync)"]
        FLOURISH["Mapas & Gráficos Ao Vivo (Flourish)"]
        WEB["servidor_remoto_2turno.py (FastAPI + Mapa TopoJSON)"]
    end

    BR_MUN --> COL_MUN
    EXT --> COL_EXT
    GOV --> COL_API
    COL_MUN --> DB
    COL_EXT --> DB
    COL_API --> DB
    DB --> R1 & R2 & R3 & R4
    R1 & R2 & R3 & R4 --> SHEETS --> FLOURISH
    DB --> WEB
```

---

## ⚙️ Principais Módulos & Funcionalidades

| Arquivo / Diretório | Descrição Técnica |
| :--- | :--- |
| [`servidor_remoto_2turno.py`](./servidor_remoto_2turno.py) | Servidor **FastAPI + Uvicorn** para orquestração remota na nuvem (`Dockerfile` / `Procfile`), monitoramento de ciclos de apuração, persistência em SQLite e sincronização com Google Sheets via Service Account. |
| [`protocolo_2turno.py`](./protocolo_2turno.py) | Orquestrador CLI de ciclo contínuo (`--once`, `--intervalo 60`, `--workers 40`) que coordena a coleta dos 5.571 municípios e a publicação imediata. |
| [`coletor_presidente_municipios_2turno.py`](./coletor_presidente_municipios_2turno.py) | Extrator multithread de alta velocidade para consolidação municipal com cruzamento automático de códigos TSE $\leftrightarrow$ IBGE 7 dígitos ([`dicionario_municipios_brasil.csv`](./dicionario_municipios_brasil.csv)). |
| [`coletor_presidente_exterior_2turno.py`](./coletor_presidente_exterior_2turno.py) | Extrator dedicado à votação no exterior (`ZZ`), geocodificando países e consulados via [`dicionario_cidades_exterior.csv`](./dicionario_cidades_exterior.csv). |
| [`gerador_recortes_2turno.py`](./gerador_recortes_2turno.py) | Motor analítico em `pandas` que gera instantaneamente os **6 recortes editoriais** em [`recortes_gerados_2turno/`](./recortes_gerados_2turno/) (Regiões, Estados, 27 Capitais, Mapa-Múndi, Tendência de Voto e Histórico). |
| [`publicador_sheets_2turno.py`](./publicador_sheets_2turno.py) | Conector resiliente de atualização em lote das abas do Google Sheets que alimentam os gráficos ao vivo da redação. |
| [`mapa_eleicoes_opovomais/`](./mapa_eleicoes_opovomais/) | Visualizador cartográfico web em **TopoJSON** (`municipios_brasil_topo.json` + `index.html`) com os resultados consolidados em tempo real. |
| [`testar_limite_e_sanidade_api.py`](./testar_limite_e_sanidade_api.py) | Suíte de validação de carga, *rate limit* e integridade de schema dos JSONs do TSE antes da abertura das urnas. |

---

## 🚀 Como Executar

### 1. Instalar dependências

```bash
pip install -r requirements.txt
```

### 2. Executar um ciclo completo de apuração municipal (5.571 cidades)

```bash
python protocolo_2turno.py --once --workers 40
```

### 3. Gerar todos os recortes analíticos a partir da base coletada

```bash
python gerador_recortes_2turno.py
```

### 4. Subir o Servidor FastAPI de Orquestração & Painel

```bash
python servidor_remoto_2turno.py
```

---

## 📬 Autor

**Ayuri Reis** — Cientista de Dados & Jornalista de Dados  
- **Portfólio:** [ayurisreis.github.io/portfolio](https://ayurisreis.github.io/portfolio/)  
- **Repositório de Microdados Eleitorais:** [github.com/AyuriSReis/eleicoes-2026-repo](https://github.com/AyuriSReis/eleicoes-2026-repo)  
- **LinkedIn:** [linkedin.com/in/ayuri-reis-026317345](https://www.linkedin.com/in/ayuri-reis-026317345/)

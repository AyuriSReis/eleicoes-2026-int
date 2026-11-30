<div align="center">
  <img src="./assets/repo-banner.svg" width="100%" alt="Apuração 2º Turno — Brasil e Exterior" />
</div>

<br/>

Scripts usados no domingo do 2º turno de 2026 para coletar a votação presidencial nos **5.571 municípios brasileiros** e nas **cidades do exterior**, gerar recortes prontos de análise e atualizar automaticamente as planilhas do Google Sheets ligadas aos gráficos da redação no Flourish.

## Como o fluxo funciona

- **Coleta paralela (`coletor_presidente_municipios_2turno.py` e `coletor_presidente_exterior_2turno.py`):** baixa os arquivos da eleição `6258` no TSE usando *pool* de conexões (`40 workers`) e cruza os códigos eleitorais com os códigos IBGE de 7 dígitos (`dicionario_municipios_brasil.csv`) e com a lista de consulados/países (`dicionario_cidades_exterior.csv`).
- **Recortes automáticos (`gerador_recortes_2turno.py`):** a partir da base consolidada, monta os CSVs em `recortes_gerados_2turno/` separados por regiões, estados, 27 capitais, mapa-múndi e tendência de voto.
- **Sincronização com Google Sheets (`publicador_sheets_2turno.py` e `servidor_remoto_2turno.py`):** envia as tabelas atualizadas a cada ciclo de 60 segundos para a planilha da redação e mantém um servidor **FastAPI** + banco **SQLite** para acompanhamento remoto, além de um mapa em TopoJSON (`mapa_eleicoes_opovomais/`).

## Principais arquivos

- `protocolo_2turno.py` — Roda o ciclo completo no terminal (coleta + recortes + envio ao Sheets), com opção `--once` ou em loop contínuo.
- `servidor_remoto_2turno.py` — Aplicação FastAPI preparada para rodar em container (`Dockerfile` / `Procfile`) e gerenciar os ciclos de apuração.
- `gerador_recortes_2turno.py` — Gera as tabelas agregadas para gráficos e mapas.
- `testar_limite_e_sanidade_api.py` — Script de teste pré-apuração para validar o formato dos JSONs e o tempo de resposta da API do TSE.

## Como executar

```bash
pip install -r requirements.txt

# Rodar uma varredura única dos municípios
python protocolo_2turno.py --once --workers 40

# Gerar os CSVs de recortes a partir dos dados baixados
python gerador_recortes_2turno.py
```

---

**Ayuri Reis** — [Portfólio](https://ayurisreis.github.io/portfolio/) · [LinkedIn](https://www.linkedin.com/in/ayuri-reis-026317345/)

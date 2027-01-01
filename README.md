# 🚚 Gestão de Frotas

![Python](https://img.shields.io/badge/Python-3.10+-blue.svg)
![Streamlit](https://img.shields.io/badge/Streamlit-App-FF4B4B)
![License](https://img.shields.io/badge/License-MIT-green)

Painel web em **Streamlit** para gestão de uma frota de veículos: rotas, manutenção, multas, checklist e histórico, com mapas e cálculo de rotas via **Google Maps**.

## ✨ Funcionalidades

- **Home / dashboard** com visão geral da frota
- **Cálculo de rotas** usando a API do Google Maps (distância, trajeto, polyline)
- **Rastreamento GPS** com visualização em mapa (pydeck)
- **Manutenção** dos veículos
- **Multas** e **checklist** de veículos
- **Histórico** de dados da frota

## 🧱 Stack

Python · Streamlit · pandas · Google Maps API · pydeck · polyline

## 🚀 Como rodar

```bash
# 1. Dependências
pip install -r requirements.txt

# 2. Variáveis de ambiente — crie um arquivo .env na raiz:
#    GOOGLE_MAPS_API_KEY=sua_chave
#    (opcional) API_KEY_LOCADORA_A / API_KEY_LOCADORA_B

# 3. Rodar
streamlit run main.py
```

## 📁 Estrutura

```
main.py                  # app Streamlit (menu multipage)
src/
  pages/                 # home, rotas, historico, multas, manutencao, checklist, gps_tracking
  services/              # integrações e regras de negócio
  controllers/           # controladores de relatório
data/                    # CSVs e dados processados
```

---

> Obtenha uma chave da Google Maps Platform no Google Cloud. Nunca versione o arquivo `.env`.

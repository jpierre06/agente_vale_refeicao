
## Estrutura do projeto

```bash
agente_vale_refeicao/
│
├── agentes/                          # Agentes de IA (LangChain + MCP)
│   ├── agente_consolida_vr.py        # Agente principal de consolidação
│   ├── agente_ingestao_dados.py      # Agente para ingestão e validação
│   └── ferramentas/                  # Ferramentas externas usadas pelos agentes
│       ├── validar_schema.py         # Valida esquema das tabelas
│       ├── mover_arquivo.py          # Move arquivos entre stage/processado/erro
│       └── carregar_tabelas_apoio.py # Popula tb_mes_competencia
│
├── dados/
│   ├── banco_dados/
│   │   └── db_vale_refeicao.db       # Banco SQLite (criado automaticamente se não existir)
│   │
│   ├── datalake/
│   │   ├── stage/                    # Dados brutos (entrada)
│   │   │   ├── admissao/
│   │   │   ├── afastamentos/
│   │   │   ├── aprendiz/
│   │   │   ├── ativos/
│   │   │   ├── desligados/
│   │   │   ├── dias_uteis/
│   │   │   ├── estagio/
│   │   │   ├── exterior/
│   │   │   ├── ferias/
│   │   │   └── sindicato_valor/
│   │   │
│   │   ├── processado/               # Dados processados com sucesso
│   │   │   ├── admissao/
│   │   │   ├── afastamentos/
│   │   │   ├── ...
│   │   │   └── vr_mensal/            # Planilhas consolidadas (sucesso)
│   │   │
│   │   ├── erro/                     # Dados com erro no processamento
│   │   │   ├── admissao/
│   │   │   ├── afastamentos/
│   │   │   ├── ...
│   │   │   └── vr_mensal/            # Planilhas com erro (nome com timestamp)
│   │   │
│   │   └── modelo/
│   │       └── VR_MENSAL.xlsx        # Modelo da planilha de saída
│   │
│   └── config/
│       └── data_competencia.json     # Ex: {"data_inicio_competencia": "2025-04-15"}
│
├── scripts/
│   ├── criar_tabelas_db.py           # Cria esquema do banco SQLite
│   ├── popular_mes_competencia.py    # Popula tb_mes_competencia com base em regras
│   └── utils_db.py                   # Funções de apoio: conectar, validar schema, etc.
│
├── requirements.txt                  # Dependências Python
│
├── docker-compose.yml                # Container Docker (Python + dependências)
│
└── README.md                         # Documentação do projeto
```
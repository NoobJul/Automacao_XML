# Automação de Notas Fiscais XML

Projeto em Python para ler arquivos XML de Notas Fiscais Eletrônicas (NF-e), extrair algumas informações e gerar uma planilha Excel.

## Funcionalidades

- Lê arquivos XML armazenados na pasta `nfs/`.
- Extrai o identificador da nota, nome da empresa emissora, nome do cliente, endereço do destinatário e peso.
- Aceita as estruturas `NFe` e `nfeProc` tratadas no código.
- Gera o arquivo `NotasFiscais.xlsx` com os dados encontrados.

## Tecnologias

- Python
- `xmltodict` — leitura dos arquivos XML.
- `pandas` — organização dos dados em tabela.
- `openpyxl` — gravação do arquivo Excel.

## Estrutura esperada

```text
Automacao_XML/
├── nfs/
│   └── arquivos_xml_aqui.xml
├── freela.py
├── requirements.txt
├── .gitignore
└── README.md
```

A pasta `nfs/` deve ser criada localmente e preenchida com os XMLs que serão processados. Por segurança, os XMLs não devem ser enviados ao repositório, pois podem conter dados pessoais e comerciais.

## Como executar

1. Instale o Python 3.
2. Clone o repositório:
   ```bash
   git clone https://github.com/NoobJul/Automacao_XML.git
   cd Automacao_XML
   ```
3. Crie e ative um ambiente virtual (opcional, mas recomendado):
   ```bash
   python -m venv .venv
   ```
4. Instale as dependências:
   ```bash
   pip install -r requirements.txt
   ```
5. Crie a pasta `nfs` e coloque nela os arquivos XML.
6. Execute:
   ```bash
   python freela.py
   ```

Ao terminar, o programa cria `NotasFiscais.xlsx` na pasta principal do projeto.

## Observações

- O script utiliza o caminho relativo `nfs/`; execute-o a partir da pasta principal do projeto.
- O projeto foi mantido simples, com foco em leitura de arquivos, extração de dados e exportação para Excel.
- Antes de usar com documentos reais, confira se os XMLs podem ser processados e armazenados de acordo com as regras de privacidade aplicáveis.

## Autor

[NoobJul](https://github.com/NoobJul)

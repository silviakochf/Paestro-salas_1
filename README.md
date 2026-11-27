# Paestro - Conferência de Salas

O Paestro é uma aplicação web (Flask) usada pela Secretaria de Educação para **conferir, em visita às unidades, se a sala de cada turma no sistema EducarWEB corresponde à sala onde a turma realmente funciona**. O sistema importa o relatório de turmas exportado do EducarWEB, apresenta uma lista interativa para marcação durante a visita (tablet ou PC) e gera o relatório final da conferência em Excel ou XML, que pode ser baixado ou enviado direto para a pasta da escola no Google Drive.

## Fluxo de uso

1. **Login** – o usuário informa a equipe, o período e a senha de acesso.
2. **Importar** – envia um ou mais relatórios HTML do EducarWEB (um por escola).
3. **Conferência de Salas** – seleciona a escola e marca cada turma como **C**, **NE** ou **SN**.
4. **Exportar** – baixa o Excel ou salva no Drive. A exportação só é liberada quando todas as turmas da escola foram verificadas.

## Funcionalidades

### Login
- Acesso protegido por senha (variável `APP_PASSWORD`). Se a variável não estiver definida, o acesso não exige senha.
- Registra a equipe e o período da visita, exibidos no topo das telas.

### Importação de relatórios (`/importar`)
- Aceita um ou vários arquivos HTML por vez, por seleção ou arrastando e soltando.
- Lê o relatório "Lista de Vagas por Série e Turma" do EducarWEB e extrai, de cada turma, o **nome**, a **sala** e o **turno**.
- Reconhece o **nome da escola** no cabeçalho do relatório. Se não conseguir, usa o nome do arquivo.
- Reconhece nomes de turma em vários formatos: `6º ANO - 1`, `6º ANO 6` (sem hífen), turmas multisseriadas, turmas de creche (`GT 0 A`, `BERÇÁRIO I A`, `MATERNAL`, `JARDIM`) e outros, pela estrutura da linha (nome, vagas, turno, sala).
- **Turmas do turno noturno são ignoradas**, pois não fazem parte da conferência.
- As turmas ficam ordenadas por série e número.
- Lista as escolas já importadas e permite removê-las.

### Conferência de Salas (`/salas`)
- Seleção da escola importada. Ao trocar de escola, a tela carrega as turmas e as marcações daquela escola.
- Tabela com número, turma, sala no sistema, turno (Manhã/Tarde) e campos de marcação.
- Marcação por turma:
  - **C** (Correto): a sala confere com o sistema.
  - **NE** (Número Errado): a sala é outra. Abre o campo **Sala real** para informar a sala correta.
  - **SN** (Sem Número): a sala não tem identificação.
  - Campo de **Observação** livre em cada turma e botão ✕ para limpar a marcação.
- Busca por turma ou sala.
- Painel de contagem (total, SN, NE, C e pendentes) e barra de progresso.
- **Salvar** grava as marcações no servidor, e elas podem ser retomadas depois ou em outro dispositivo. **Limpar** apaga todas as marcações da escola.
- O botão **Exportar** só é habilitado quando não há turmas pendentes. Ao clicar, as marcações são salvas e o sistema abre a tela de exportação.

### Exportação (`/exportar`)
- **Baixar no dispositivo**: gera o Excel (`.xlsx`) da escola.
- **Salvar no Google Drive**: gera o Excel e envia para a pasta escolhida. As pastas das escolas aparecem em uma lista com busca.
- Arquivos nomeados como `conferencia_salas_<escola>_<dd-mm-aaaa>`.

### Relatórios gerados

**Excel (3 abas)**
- **Detalhamento Completo**: todas as turmas com turno, série, sala no sistema, status colorido (verde = C, vermelho = NE, amarelo = SN, cinza = pendente), sala real e observação. Tem filtro e cabeçalho fixo.
- **Problemas**: resumo por série e listas separadas de turmas com NE (com a sala real informada) e com SN.
- **Resumo**: indicadores de total, corretas, NE, SN e pendentes, com percentuais, progresso da verificação e distribuição por série.

**XML**
- Resumo e lista de turmas com nome, sala do sistema, turno, status, sala real e observação. O endpoint existe para integração e envio ao Drive, mas não há botão para ele na tela atual.

### Integração com o Google Drive
- O envio é feito por um **Google Apps Script** (webhook), que recebe o arquivo e grava na pasta indicada.
- `FOLDER_MAP` (em `app/config.py`) associa o nome de cada escola à sua pasta no Drive. A lista exibida na tela de exportação vem desse mapa.
- Existe também uma pasta padrão (`DEFAULT_FOLDER_ID`, em `app/services/drive_service.py`), usada quando nenhuma pasta é informada.

## Estrutura do projeto

```
Paestro-salas_1-main/
├── run.py                      # Ponto de entrada (servidor Flask)
├── setup_and_run.bat           # Configura o ambiente e inicia no Windows
├── requirements.txt
├── .env.example
└── app/
    ├── __init__.py             # Fábrica da aplicação
    ├── config.py               # Configurações e FOLDER_MAP (escola -> pasta do Drive)
    ├── routes.py               # Páginas e API
    ├── logic/
    │   ├── data.py                    # Leitura/gravação dos dados (JSON compartilhado)
    │   ├── parser_salas_meta.py       # Lê o HTML do EducarWEB (turma, sala, turno, escola)
    │   ├── relatorio_salas.py         # Gera o Excel da conferência
    │   └── relatorio_salas_xml.py     # Gera o XML da conferência
    ├── services/
    │   ├── drive_service.py           # Envio de arquivos ao Drive (Apps Script)
    │   └── excel_service.py           # Módulo antigo, não usado pela conferência de salas
    ├── static/                 # CSS, JavaScript e imagens
    └── templates/              # index, importar, salas, exportar
```

## Rotas principais

| Rota | Função |
|------|--------|
| `GET /`, `/importar`, `/salas`, `/exportar` | Telas do sistema |
| `POST /api/login` | Autentica e registra equipe e período |
| `GET /api/get_current_user` | Retorna a equipe e o período atuais |
| `POST /api/upload` | Importa os HTMLs do EducarWEB |
| `GET /api/get_schools` | Lista as escolas importadas |
| `GET /api/get_imported_files` | Lista as importações e a quantidade de turmas |
| `POST /api/delete_file` | Remove uma escola importada |
| `POST /api/get_salas_turmas` | Retorna turmas e marcações de uma escola |
| `POST /api/save_salas_marks` | Salva as marcações |
| `POST /api/exportar_relatorio_salas` | Baixa o Excel |
| `POST /api/exportar_relatorio_xml` | Baixa o XML |
| `POST /api/export_excel_drive` | Envia o Excel ao Drive |
| `POST /api/export_xml_drive` | Envia o XML de uma escola ao Drive |
| `POST /api/exportar_todas_xml_drive` | Envia o XML de todas as escolas às pastas mapeadas |
| `GET /api/list_drive_folders` | Lista as pastas do `FOLDER_MAP` |

## Configuração

Crie um arquivo `.env` na raiz do projeto:

```
APP_PASSWORD=sua_senha_de_acesso
SECRET_KEY=uma_chave_secreta_longa
GOOGLE_APPS_SCRIPT_URL=https://script.google.com/macros/s/.../exec
```

- `APP_PASSWORD`: senha de login do sistema.
- `SECRET_KEY`: assina as sessões. Em produção, defina um valor fixo, senão ele é gerado a cada reinício.
- `GOOGLE_APPS_SCRIPT_URL` (opcional): endereço do Apps Script que grava no Drive. Se não for definido, usa o endereço padrão do código.

O arquivo `.env` não deve subir para o GitHub (já está no `.gitignore`).

Para incluir uma nova escola na exportação para o Drive, adicione o nome dela e o ID da pasta em `FOLDER_MAP`, no arquivo `app/config.py`.

## Execução

- **Localmente (Windows):** execute `setup_and_run.bat`. O script cria o ambiente virtual, instala as dependências, inicia o servidor e abre `http://127.0.0.1:5000`.
- **Manualmente:** `pip install -r requirements.txt` e depois `python run.py`.
- **Servidor (ex.: Render):** use `gunicorn run:app` como comando de inicialização e configure as variáveis de ambiente acima.

## Informações técnicas

- Backend: Flask (`app/routes.py`, fábrica em `app/__init__.py`).
- Leitura dos relatórios: `lxml`. Excel: `openpyxl`.
- Os dados (escolas importadas e marcações) ficam em `session_data/SHARED_VISIT_DATA.json`, **compartilhado entre todos os usuários** do servidor. Equipes diferentes trabalhando ao mesmo tempo veem as mesmas escolas e marcações.
- O limite de tamanho de upload está definido em `app/config.py`.

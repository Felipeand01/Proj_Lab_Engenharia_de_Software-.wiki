

## 1. Objetivo da TG2

A TG2 teve como objetivo iniciar o desenvolvimento do **Amigo da Vizinhança**, configurando o ambiente de trabalho do grupo e validando a comunicação entre as principais camadas da arquitetura.

Nesta etapa, foram configurados o frontend, o backend e o banco de dados, além da implementação de um teste de integração entre essas três partes.

---

## 2. Arquitetura implementada

A arquitetura inicial do projeto foi organizada da seguinte forma:

```text
Aplicativo móvel
React Native + Expo
        ↓
   HTTPS / JSON
        ↓
API REST
Python + FastAPI
        ↓
   SQLAlchemy
        ↓
PostgreSQL
Banco de dados
```

O frontend realiza requisições para a API REST. O backend concentra a comunicação com o banco de dados utilizando SQLAlchemy e PostgreSQL.

Os serviços relacionados a mapas, localização, geocodificação e armazenamento de fotografias serão incorporados nas próximas etapas do desenvolvimento.

---

## 3. Tecnologias utilizadas

### Frontend
- React Native
- Expo

### Backend
- Python
- FastAPI
- SQLAlchemy

### Banco de dados
- PostgreSQL

### Ambiente de desenvolvimento
- Git
- GitHub
- GitHub Codespaces
- Docker
- Docker Compose

### Tecnologias previstas para as próximas etapas
- MapLibre
- OpenStreetMap
- Expo Location
- Nominatim
- Cloudinary

---

## 4. Estrutura inicial do projeto

```text
├── .devcontainer/
│   └── devcontainer.json
│
├── backend/
│   ├── app/
│   │   ├── __init__.py
│   │   ├── database.py
│   │   ├── init_db.py
│   │   ├── main.py
│   │   └── models.py
│   └── requirements.txt
│
├── database/
│
├── mobile/
│   ├── assets/
│   ├── App.js
│   ├── app.json
│   ├── index.js
│   ├── package.json
│   └── package-lock.json
│
├── docker-compose.yml
├── .gitignore
└── README.md
```

---

## 5. Teste de integração da arquitetura

Foi desenvolvido um teste para validar o fluxo:

```text
Frontend → Backend → Banco de Dados → Backend → Frontend
```

O frontend desenvolvido com React Native e Expo realiza uma requisição para a API FastAPI.

A API acessa o PostgreSQL por meio do SQLAlchemy e retorna o resultado para a interface.

Quando a comunicação ocorre corretamente, o sistema apresenta:

```text
Conexão realizada com sucesso!

Frontend: React Native + Expo
Backend: FastAPI
Banco de dados: amigo_vizinhanca
Usuário PostgreSQL: amigo_user
Status: ok
```

O endpoint utilizado para verificar a conexão com o banco é:

```text
GET /db-health
```

Exemplo de resposta:

```json
{
  "status": "ok",
  "database": "amigo_vizinhanca",
  "user": "amigo_user"
}
```

---

## 6. Modelo de dados inicial

Como primeiro passo da implementação do modelo de dados, foi criada a entidade **Categoria**.

A tabela `categorias` possui:

| Campo | Tipo | Descrição |
|---|---|---|
| id | Integer | Identificador único da categoria |
| nome | String(50) | Nome da categoria, obrigatório e único |

Foram cadastradas inicialmente as seguintes categorias:

- Iluminação
- Limpeza
- Infraestrutura
- Segurança
- Outros

Também foi implementado o endpoint:

```text
GET /categorias
```

Exemplo de resposta:

```json
[
  {"id": 1, "nome": "Iluminação"},
  {"id": 2, "nome": "Limpeza"},
  {"id": 3, "nome": "Infraestrutura"},
  {"id": 4, "nome": "Segurança"},
  {"id": 5, "nome": "Outros"}
]
```

As categorias também foram integradas ao frontend, permitindo visualizar os dados obtidos diretamente do PostgreSQL por meio da API.

---

## 7. Portas utilizadas

| Porta | Serviço |
|---|---|
| 8000 | FastAPI |
| 8081 | Expo / Metro |
| 5432 | PostgreSQL |

---

## 8. Execução do projeto

### Banco de dados

Na raiz do projeto:

```bash
docker compose up -d db
```

### Backend

Ativar o ambiente virtual:

```bash
source backend/.venv/bin/activate
```

Executar o FastAPI:

```bash
uvicorn backend.app.main:app --host 0.0.0.0 --port 8000 --reload --reload-dir backend
```

### Frontend

Entrar na pasta:

```bash
cd mobile
```

Executar o Expo:

```bash
npx expo start --web --port 8081
```

---

## 9. Organização da Sprint

As atividades da TG2 foram organizadas no GitHub utilizando **Issues** e o Milestone:

**TG2 - Sprint 2**

As tarefas técnicas foram concluídas e utilizadas para acompanhar o progresso do desenvolvimento.

---

## 10. Resultado da TG2

Ao final da TG2, foi possível validar a integração entre:

- React Native + Expo;
- FastAPI;
- SQLAlchemy;
- PostgreSQL.

Também foi implementado o primeiro modelo de dados real do sistema, representado pela entidade **Categoria**, juntamente com o endpoint `GET /categorias`.

Com isso, a estrutura inicial necessária para continuar o desenvolvimento do MVP ficou preparada para as próximas etapas.
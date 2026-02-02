# API Simples com FastAPI

API REST simples desenvolvida com FastAPI para demonstração de endpoints básicos.

## Endpoints

- `GET /health` - Verifica o status da API
- `GET /hello?name=` - Retorna uma saudação personalizada
- `POST /echo` - Retorna o texto enviado e seu comprimento
- `GET /sum?a=&b=` - Retorna a soma de dois números

## Instalação

```bash
pip install -r requirements.txt
```

## Executar localmente

```bash
uvicorn app.main:app --reload
```

A API estará disponível em `http://localhost:8000`

## Testes

```bash
python -m pytest test/ -v
```

## Docker

### Construir a imagem

```bash
docker build -t minha-api .
```

### Executar o container

```bash
docker run -p 8000:8000 minha-api
```

## Estrutura do Projeto

```
.
├── app/
│   ├── __init__.py
│   └── main.py
├── test/
│   └── test_main.py
├── Dockerfile
├── requirements.txt
└── README.md
```

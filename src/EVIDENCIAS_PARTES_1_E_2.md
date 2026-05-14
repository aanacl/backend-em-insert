# Evidências — Partes 1 e 2

## Identificação
Nome do aluno:
Turma:
Data:

---

## 1. Link do meu repositório GitHub

https://github.com/SEU_USUARIO/backend-em-insert

---

## 2. Comprovação do remote configurado

git remote -v

origin  https://github.com/SEU_USUARIO/backend-em-insert.git (fetch)
origin  https://github.com/SEU_USUARIO/backend-em-insert.git (push)

---

## 3. Comprovação dos commits

git log --oneline

8a46207 (HEAD -> main) Configura projeto insert
4ffe899 Rename project section from 'Parte 2' to 'Insert'
ea330b7 Inserção de 3 registros de leituras
dba6585 Filtra Leituras por data
ba38040 Update DB_PASSWORD in .env-exemplo
3a9d2b0 Commit inicial

---

## 4. Comprovação do status do projeto

git status

Changes not staged for commit:
  (use "git add <file>..." to update what will be committed)
  (use "git restore <file>..." to discard changes in working directory)
        modified:   src/server.js

Untracked files:
  (use "git add <file>..." to include in what will be committed)
        src/EVIDENCIAS_PARTES_1_E_2.md

no changes added to commit (use "git add" and/or "git commit -a")

---

## 5. Comprovação da execução do projeto

npm run dev
> backend-em-parte-2@1.0.0 dev
> nodemon src/server.js

[nodemon] 3.1.14
[nodemon] to restart at any time, enter `rs`
[nodemon] watching path(s): *.*
[nodemon] watching extensions: js,mjs,cjs,json
[nodemon] starting `node src/server.js`
Banco db_em já existe.
Conexão com PostgreSQL realizada com sucesso.
Tabela sincronizada com sucesso.
Tabela leituras já possui dados.
Servidor rodando em http://localhost:3000
---

## 6. Teste da rota de todas as leituras

http://localhost:3000/api/leituras



---

## 7. Comprovação da rota raiz alterada

http://localhost:3000/

{
  "mensagem": "API Estação Meteorológica",
  "descricao": "API para consulta de leituras meteorológicas armazenadas no PostgreSQL.",
  "rotasDisponiveis": {
    "listarTodasAsLeituras": "GET /api/leituras",
    "pesquisarLeiturasPorData": "GET /api/leituras/data/2026-04-01"
  },
  "formatoDaData": "YYYY-MM-DD",
  "exemploDeUso": "http://localhost:3000/api/leituras/data/2026-04-01"
}
---

## 8. Teste da rota de pesquisa por data

http://localhost:3000/api/leituras/data/2026-04-01

{
  "dataPesquisada": "2026-04-01",
  "total": 3,
  "leituras": [
    {
      "id": 1,
      "station_id": "EM-ARACATUBA-01",
      "timestamp": "2026-04-01T11:00:00.000Z",
      "temperature_c": 24.5,
      "humidity_pct": 72.1
    },
    {
      "id": 2,
      "station_id": "EM-ARACATUBA-01",
      "timestamp": "2026-04-01T12:00:00.000Z",
      "temperature_c": 25.8,
      "humidity_pct": 69.4
    },
    {
      "id": 3,
      "station_id": "EM-ARACATUBA-01",
      "timestamp": "2026-04-01T13:00:00.000Z",
      "temperature_c": 27.2,
      "humidity_pct": 65.8
    }
  ]
}

---

## 9. Teste de data inválida

http://localhost:3000/api/leituras/data/01-04-2026

{
  "mensagem": "Formato de data inválido. Use o formato YYYY-MM-DD.",
  "exemplo": "2026-05-11"
}

---

## 10. Código alterado na rota raiz

app.get('/', (req, res) => {
  return res.json({
    mensagem: 'API Estação Meteorológica',
    descricao: 'API para consulta de leituras meteorológicas armazenadas no PostgreSQL.',
    rotasDisponiveis: {
      listarTodasAsLeituras: 'GET /api/leituras',
      pesquisarLeiturasPorData: 'GET /api/leituras/data/2026-04-01',
    },
    formatoDaData: 'YYYY-MM-DD',
    exemploDeUso: 'http://localhost:3000/api/leituras/data/2026-04-01',
  });
});

---

## 11. Observação final

Consegui clonar, configurar, executar, testar, alterar a rota raiz, testar a pesquisa por data e publicar o projeto no meu GitHub.


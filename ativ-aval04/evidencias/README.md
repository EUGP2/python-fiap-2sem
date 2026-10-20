# Evidências da revisão de 20/10/2026

`testes-2026-10-20.txt` contém a saída da suíte automática: 33 testes aprovados.
Os testes usam mocks para Oracle e HTTP; nenhum registro real foi criado,
alterado ou excluído, e nenhuma senha integra estas evidências.

Para repetir, na pasta `ativ-aval04`:

```bat
.venv\Scripts\python -m unittest discover -s tests -v
```

São verificados CRUD pelas rotas, validações, confirmação/cancelamento,
duplicidade, SQL com binds, commit/rollback, fechamento de recursos, JSON,
exportações HTML/JSON e erros da API de CEP.

Continuam pendentes a demonstração com Oracle real e a exportação final do
`eventtech.json`, conforme o roteiro do README principal. Não foram incluídas
capturas ou arquivos fictícios como se viessem de um banco real.

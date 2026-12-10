# **2º SEMESTRE - FIAP - PYTHON** 🐍
## Já aprendemos no sem. passado:
- Condições
- Repetições
- Listas
- Funções

## Neste sem. aprendemos:
- Tuplas
- Dicionários
- CRUD em listas
- ... e muito mais

## Acesso ao Oracle

As aulas de `aulav07`, `aulav08` e a atividade `ativ-aval03` leem
`ORACLE_USER` e `ORACLE_PASSWORD` das variáveis de ambiente. Não coloque
usuário e senha diretamente no código. No PowerShell, antes de executar:

```powershell
$env:ORACLE_USER = Read-Host "Usuário Oracle"
$env:ORACLE_PASSWORD = [System.Net.NetworkCredential]::new("", (Read-Host "Senha Oracle" -AsSecureString)).Password
py ativ-aval03/atividade_vidapet.py
```

A senha não aparece na tela nem precisa ser escrita no histórico de comandos.
Feche esse terminal ao terminar. Para o EventTech (`ativ-aval04`), siga as
instruções do README da atividade e use o `.env` local, ignorado pelo Git.

Uma credencial foi publicada em versões antigas e também estava em aulas
deste repositório. Ela foi retirada dos arquivos atuais, mas continua no
histórico. O titular da conta deve trocar a senha no Oracle, mesmo após esta
correção. A remoção do código não revoga a senha e não comprova sua troca.

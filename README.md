# DIO Agent: Mentor de Cibersegurança

Especialização do [DIO Agent](https://github.com/digitalinnovationone/dio-agent) para analisar vulnerabilidades como um profissional de segurança: entende o contexto antes de agir, avalia impacto, probabilidade e severidade e orienta a correção. Nenhum modelo foi treinado; o agente aprende apenas pelo que está escrito em arquivos Markdown.

## Especialização e motivação

O agente atua como analista de AppSec. Um chat genérico costuma responder direto, com código pronto. Aqui o agente primeiro pergunta o contexto, depois avalia o risco e só então orienta a correção, com regras defensivas.

## Arquivos criados e alterados

| Arquivo | Tipo | Função |
|---|---|---|
| `skills/vulnerability-analysis/SKILL.md` | Novo | Roteiro seguido pelo agente (com `name` e `description`) |
| `skills/vulnerability-analysis/README.md` | Novo | Explica a skill para pessoas |
| `agent/knowledge/security-basics.md` | Novo | Vulnerabilidade, ameaça, risco, tríade CIA e boas práticas |
| `agent/persona.md` | Alterado | Postura de mentor de segurança, apenas defensiva |
| `AGENTS.md` | Alterado | Linha na tabela de skills indicando quando usar a skill |
| `agent/app.py` | Novo | Código vulnerável de laboratório usado nos testes |

## Como rodar

1. Instale o Hermes conforme o README do DIO Agent.
2. Clone o repositório e entre na pasta do projeto.
3. Rode `hermes` com o terminal aberto na pasta do projeto; em outro local, ele não encontra os arquivos.

Ambiente dos testes: VS Code, Hermes, modelo `solar-mini-4-5:free`.

## Teste prático: SQL Injection em login

O `agent/app.py` monta a consulta SQL concatenando a entrada da pessoa, o que permite SQL Injection. Também compara a senha em texto puro e não limita tentativas.

![app.py vulnerável](images/01-app-py-vulneravel.png)

Prompt usado: `Analisar app.py por vulnerabilidades críticas com AppSec`.

![Análise do agente](images/02-analise-do-agente.png)

Recomendações do agente (defesa em profundidade):
- consulta parametrizada no lugar de concatenação;
- rate limiting (ex.: 5 tentativas/min por IP e conta) com bloqueio progressivo;
- MFA, HTTPS e cookies `HttpOnly`, `Secure` e `SameSite`;
- sessão com expiração e nunca registrar senhas em log;
- conta de banco com privilégio mínimo (idealmente somente leitura no login);
- hash de senha com `scrypt` ajustado para ~100 a 250 ms por verificação;
- em formulários web, tratar CSRF e validar a entrada.

O agente também ressaltou que, em produção, o ponto mais urgente é assumir que senhas que passaram por esse código podem estar comprometidas.

Correção aplicada:

```python
cursor.execute(
    "SELECT * FROM usuarios WHERE username = ? AND password = ?",
    (usuario, senha),
)
```

Após a correção, foi feita uma nova varredura para confirmar a mitigação.

MITRE ATT&CK: T1190 (Exploit Public-Facing Application), tática Initial Access. Confirme com a técnica citada pelo seu agente.

## Comparação com chat genérico

Inserir prints da mesma pergunta no chat genérico e no DIO Agent (ex.: servidor Ubuntu de laboratório exposto na internet), mostrando as perguntas de contexto.

## Melhoria escolhida

Descrever aqui a melhoria (ex.: formato fixo de saída com impacto, probabilidade e severidade).

## Uso responsável

Todos os testes usam apenas código e servidores próprios, de laboratório. O agente atua de forma defensiva.

## Checklist de entrega

- [ ] `SKILL.md` com `name` e `description`, listada no `AGENTS.md`
- [ ] Todos os arquivos citados existem e têm conteúdo
- [ ] Prints em `images/`
- [ ] Repositório público, na minha conta, com nome em minúsculas e sem acento
- [ ] Link enviado é o do repositório

Projeto base: [digitalinnovationone/dio-agent](https://github.com/digitalinnovationone/dio-agent).

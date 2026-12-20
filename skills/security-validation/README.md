# Skill: Validação de Correções de Segurança (`security-validation`)

Esta skill ensina o **DIO Agent** a orientar estudantes na etapa de **validação de correções de segurança** em ambiente de laboratório. Em vez de apenas olhar para o código alterado e dizer "parece bom", o agente conduz um processo estruturado para comprovar que a falha foi mitigada e que a aplicação continua funcionando.

## Quando o agente usa esta skill

O agente ativa esta skill automaticamente quando você:
- Termina de corrigir uma falha (como trocar uma consulta SQL concatenada por uma consulta parametrizada) e quer confirmar se funcionou;
- Pede para fazer uma nova varredura ou teste após aplicar uma melhoria de segurança;
- Quer aprender como testar se uma validação de entrada ou configuração defensiva realmente protege o sistema.

## Como ela funciona

1. **Coleta de contexto:** o agente pergunta o que foi corrigido, em qual tecnologia e em qual ambiente de laboratório o projeto roda.
2. **Avaliação de risco:** analisa **impacto**, **probabilidade** e **severidade** caso a mitigação esteja incompleta.
3. **Planejamento dos testes:** ajuda você a definir o **caso funcional** (uso normal) e o **caso de segurança** (entrada inesperada em laboratório).
4. **Leitura de evidências:** orienta a checar não só se o ataque foi bloqueado, mas também se erros internos não estão vazando informações sensíveis.
5. **Consolidação:** pede para você explicar o porquê da correção funcionar e incentiva o registro de evidências para o portfólio.

## Exemplo de uso

> *"Troquei a query do meu `app.py` local para consulta parametrizada no SQLite. Como posso validar se o SQL Injection foi realmente mitigado sem quebrar o login?"*

## Regras e limites

- **Uso exclusivo em laboratório:** a skill só atua em códigos, aplicações e servidores próprios de estudo.
- **Abordagem defensiva e didática:** o agente não entrega scripts de exploração ofensiva prontos; ele guia você a construir e entender seus próprios testes de verificação.

## Arquivos desta pasta

- [`SKILL.md`](SKILL.md): roteiro passo a passo seguido pelo agente.
- `README.md`: documentação humana explicando o propósito e o funcionamento da skill.

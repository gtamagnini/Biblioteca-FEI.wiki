|  | UC_06 - Pagar Multa |
| --- | --- |
| Atores | Aluno, API Banco |
| Prioridade | Essencial |
| Função | Pagar multa emitida |
| Pré-Condições | Estar em débito com a biblioteca |
| Pós-Condições | Aluno está apto para solicitar empréstimo do livro |
***
## <strong>Fluxo Principal</strong>
*  Aluno seleciona a multa 
*  Sistema gera boleto [FS001]
*  Aluno realiza pagamento [FS002]
*  API do Banco processa pagamento [FS003]
***
## <strong>Fluxo Alternativo</strong>
Não há fluxo alternativo
***
## <strong>Fluxo de Exceção</strong>
*  Sistema não gera o boleto [FS001]
*  Aluno não consegue realizar o pagamento [FS002]
*  API não processa o pagamento [FS003]





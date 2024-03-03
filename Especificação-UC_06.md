|  | UC_06 - Pagar Multa |
| --- | --- |
| Atores | Aluno, Banco |
| Prioridade | Essencial |
| Função | Pagar pendências |
| Pré-Condições | Estar em débito com a biblioteca |
| Pós-Condições | Aluno está apto para alugar |
***
## <strong>Fluxo Principal</strong>
*  Aluno seleciona a pendência 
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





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
*  Sistema gera boleto 
*  Aluno realiza pagamento 
*  API do Banco processa pagamento 
***
## <strong>Fluxo Alternativo</strong>
Não há fluxo alternativo
***
## <strong>Fluxo de Exceção</strong>

#### FS001 - Falha ao gerar boleto  
* Falha na geração do boleto entre o Banco e o sistema da biblioteca 
  
#### FS002 - API não processa o pagamento  
* Sistema não encontra o pagamento já realizado

***








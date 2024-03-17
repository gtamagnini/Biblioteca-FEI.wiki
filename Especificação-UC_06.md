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

* FS001 - Aluno não está matriculado na FEI  
    Sistema solicitará que o aluno se direcione a secretária 

* FS002 - Aluno já está cadastrado no sistema  
    Sistema informará que o aluno já consta cadastro 
  
* FS003 - Aluno digita o RA incorreto  
    Sistema informará que a credencial está incorreta

***

*  Sistema não gera o boleto [FS001]
*  Aluno não consegue realizar o pagamento [FS002]
*  API não processa o pagamento [FS003]





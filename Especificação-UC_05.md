|  | UC_05 - Renovar Empréstimo |
| --- | --- |
| Atores | Aluno |
| Prioridade | Opcional |
| Função | Renovar empréstimo do livro |
| Pré-Condições |Estar com o livro emprestado|
| Pós-Condições |Continuar com o livro por mais tempo|
***
## <strong>Fluxo Principal</strong>
*  Escolher o livro que deseja renovar
***
## <strong>Fluxo Alternativo</strong>
Não há fluxo alternativo
***
## <strong>Fluxo de Exceção [FS001]</strong>
*  Aluno estar em débito(multa) com a biblioteca
*  Não ter livro alugado

## <strong>Fluxo de Exceção </strong>

* FS001 - Aluno está em débio (multa) com a biblioteca  
    Sistema não permitirá que prossiga com a renovação 

* FS002 - Aluno já está cadastrado no sistema  
    Sistema informará que o aluno já consta cadastro 
  
* FS003 - Aluno digita o RA incorreto  
    Sistema informará que a credencial está incorreta

***






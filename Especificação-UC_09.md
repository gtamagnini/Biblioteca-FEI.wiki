|  | UC_09 - Devolver Livro |
| --- | --- |
| Atores | Funcionário  |
| Prioridade | Essencial |
| Função | Registrar a devolução do livro por parte do Aluno |
| Pré-Condições | Ter o livro novamente em posse da biblioteca |
| Pós-Condições | Livro disponível para empréstimo |
***
## <strong>Fluxo Principal</strong>
*  Funcionário confere se o livro devolvido é o mesmo que foi emprestado 
*  Funcionário verifica o estado do livro 
*  Funcionário registra a devolução do livro
***
## <strong>Fluxo Alternativo</strong>
Não há fluxo alternativo
***
## <strong>Fluxo de Exceção</strong>
*  Funcionário percebe que o livro devolvido não coincide com o emprestado [FS001]
*  Funcionário percebe que livro não está em perfeitas condições [FS002]

## <strong>Fluxo de Exceção </strong>

* FS001 - Aluno não está matriculado na FEI  
    Sistema solicitará que o aluno se direcione a secretária 

* FS002 - Aluno já está cadastrado no sistema  
    Sistema informará que o aluno já consta cadastro 

***






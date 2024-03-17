|  | UC_07 - Emprestar Livro |
| --- | --- |
| Atores | Funcionário |
| Prioridade | Essencial |
| Função | Emprestar o livro para o aluno |
| Pré-Condições | Aluno deve requisitar o empréstimo livro |
| Pós-Condições | Aluno está apto para levar o livro |
***
## <strong>Fluxo Principal</strong>
*  Funcionário visualiza as pendências(multas) do aluno 
*  Funcionário registra empréstimo 
***
## <strong>Fluxo Alternativo</strong>
Não há fluxo alternativo
***
## <strong>Fluxo de Exceção</strong>
*  Aluno possui débito e empréstimo não pode ser registrado 
*  Erro ao registrar o empréstimo 

## <strong>Fluxo de Exceção </strong>

* FS001 - Aluno não está matriculado na FEI  
    Sistema solicitará que o aluno se direcione a secretária 

* FS002 - Aluno já está cadastrado no sistema  
    Sistema informará que o aluno já consta cadastro 
  
* FS003 - Aluno digita o RA incorreto  
    Sistema informará que a credencial está incorreta

***




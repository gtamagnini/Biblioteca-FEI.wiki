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

#### FS001 - Aluno possui débito e empréstimo não pode ser registrado  
* Sistema não permitirá que o aluno conclua o empréstimo do livro e informará sobre a pendência 

#### FS002 - Erro ao registrar o empréstimo  
* Falha no sistema após concluir o empréstimo

***




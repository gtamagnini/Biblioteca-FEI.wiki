|  | UC_03 - Reservar Livro |
| --- | --- |
| Atores | Aluno |
| Prioridade | Opcional |
| Função | Realizar reserva do livro |
| Pré-Condições | Aluno deve selecionar um livro|
| Pós-Condições | Livro reservado com sucesso |
***
## <strong>Fluxo Principal</strong>
*  Aluno preenche o formulário 
*  Aluno confirma a reserva 
*  Sistema valida as informações 
***
## <strong>Fluxo Alternativo</strong>
Não há fluxo alternativo
***
## <strong>Fluxo de Exceção</strong>
*  Aluno informa credenciais incorretas [FS001]
*  **O livro já está em acervo **

* FS001 - Aluno preenche o formulário incorretamente
    Sistema solicitará que o aluno se direcione a secretária 

* FS002 - Livro já está em acervo
    Sistema informará que o aluno já consta cadastro 


***






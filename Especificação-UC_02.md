|  | UC_02 - Logar |
| --- | --- |
| Atores | Aluno |
| Prioridade | Essencial |
| Função | Realizar login no sistema  |
| Pré-Condições | Aluno deve estar cadastrado no sistema |
| Pós-Condições | Login realizado com sucesso  |
***
## <strong>Fluxo Principal</strong>
*  Aluno insere as credenciais 
*  Sistema autoriza login 
***
## <strong>Fluxo Alternativo</strong>
Não há fluxo alternativo.
***
## <strong>Fluxo de Exceção </strong>

* FS001 - Aluno digita as credenciais incorretas
    Sistema informará que o login e senha estão incorretos

* FS002 - Cadastro não encontrado
    Sistema informará que  usuário não existe
  
* FS003 - Falha no sistema
    Falha de comunicação entre o banco de dados

***




|  | UC_01 - Cadastrar Aluno |
| --- | --- |
| Atores | Funcionário, Aluno |
| Função | Cadastrar aluno no Sistema da Biblioteca. |
| Prioridade | Essencial |
| Pré-Condições | O aluno deve estar matriculado na FEI |
| Pós-Condições | Aluno cadastrado com sucesso |
***
## <strong>Fluxo Principal</strong>
*  Aluno solicita cadastro 
*  Aluno digita o RA
*  Funcionário verifica matrícula
***
## <strong>Fluxo Alternativo</strong>
Não há fluxo alternativo
***
## <strong>Fluxo de Exceção </strong>

|  | FS001 - Aluno não está matriculado na FEI  |
| --- | --- |
|  | Sistema solicitará que o aluno se direcione a secretária |
|  | FS002 - Aluno já está cadastrdo no sistema  |
|  | Sistema informará que o aluno já consta cadastro |

|  | FS002 - Aluno já está cadastrdo no sistema  |
| --- | --- |
|  | Sistema informará que o aluno já consta cadastro |

|  | FS003 - Aluno digita o RA incorreto  |
| --- | --- |
|  | Sistema informará que a credencial digitada está incorreta |
***








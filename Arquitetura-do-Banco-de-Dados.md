## Arquitetura do Banco de Dados

O nosso sistema foi idealizado usando um banco MySQL devido ao conhecimento da equipe do projeto, temos maior conhecimento sobre bancos relacionais do que bancos NoSQL, desse modo com o levantamento dos requisitos do projeto e detalhando os requisitos chegamos a seguinte modelagem do banco.

![ModeloLogico](https://raw.githubusercontent.com/guaranait/ControleAtivos/dev/Documenta%C3%A7%C3%A3o/Banco%20de%20Dados/Modelo%20Logico/CadastroDeAtivo.png)

As tabelas **"PERFIL"** , **"USUARIOS_SISTEMA"** e **"LOGIN"** são tabelas criadas apenas para controle de acesso ao sistema de ativos, portanto para que um colaborador da empresa tenha acesso ao sistema ele precisa ou estar de posse do usuário administrativo que lhe concederá acesso total ao sistema, ou deve ser incluído por um administrador na tabela **"USUARIOS_SISTEMAS"** informando o seu "ID" de funcionário, o "ID_PERFIL" que é o código equivalente ao perfil registrado na tabela **"PERFIL"** e a "SENHA" que é senha para acesso ao sistema.

Quanto as outras entidades descriminadas no modelo acima, são para controlar as informações relativas ao ativo / imobilizado da empresa, e em um sistema de controle de ativos uma das principais informações que devem ser registradas é a de quem e quando foi realizado o empréstimo de um determinado ativo, portanto quando o administrador do sistema informar que realizou a entrega deste imobilizado para um funcionário a informação ficará registrada na tabela de **"EMPRESTIMO"**, e no momento que ele mandar registrar a informação no banco, teremos algumas validações para garantirmos a consistência da informação, portanto o "ID_FUNCIONARIO" informado no formulário deverá estar registrado na tabela **"FUNCIONARIO"**.

Em cada entidade incluímos quatro campos para controle do sistema, a fim de ter informações de log, são eles:

1. **CRIADO_POR**: Onde iremos inserir a informação de quem fez o registro de cada informação inserida em cada entidade.

2. **MODIFICADO_POR**: Onde será informado quem fez a ultima alteração do registro em cada entidade.

3. **DT_CRIACAO**: Esse campo irá contemplar a informação da data e hora em que o registro foi inserido na tabela pelo sistema, no nosso projeto iremos utilizar uma função do java que nos retornará a data e hora da jvm no momento em que o registro foi inserido, e essa é a informação que será gravada na tabela.

4. **DT_MODIFICACAO**: Neste campo será incluída a informação de quando foi a data e hora da ultima alteração do registro, este campo também terá a informação vinda da função do java.
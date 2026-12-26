no github tem diferenca entre variavel e variaveis de ambiente, como o nome ja diz, variavel de ambiente é só no ambiente, então seria apenas no maximo em um repositorio, falando a nivel de workflow, ou a nivel de jobs e actions. 
uma variavel declarada no github pode ser utilizada por toda a empresa por exemplo, em diversos projetos diferentes, em centanas de repositorios.
um exemplo disso seria a configuração de login da action do docker, pra nao passar hardcoded ele espera no login var.DOCHERHUB_USERNAME e na senha secrets.DOCHERHUB_TOKEN, as secrets pode se dizer que tambem sao variaveis, porem o valor delas não pode ser obitido, é secreto, diferente do valor da variavel que fica exposto.

as variaveis podem ser criadas a nivel de repositorio e a nivel de organização

a nivel de organização é necessaio a conta com organização criada, são declaradas lá as variaveis que todo mundo pode utilizar.



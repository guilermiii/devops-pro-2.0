runners
existem o github hosted runner -> gerenciado pela github
existe o self hosted runner -> criado e gerenciado por nos mesmos, implantado dentro de um datacenter ou cluster em nuvem.
2000 minutos no plano free de conta free em repositorios publicos.

por questao de compliance e alguma especificidade utilizamos o self-hosted

tipos de runners do github:
existem varios, baseados em linux, windows, macOs, consultar a documentação para ver os recursos disponiveis em cada runner
existem runners para repos privados e publicos.

a versão free aborda os runners do tipo standard

usamos o runner do github quando na pipeline declaramos o runs-on: 

direto no log da execucao da pipeline, tem um link em included software que manda para um repositorio que mostra tudo que está instalado no runner.

para agentes de execucao podemos utilizar containers tambem.

podemos adicionar novos pacotes no runner. ele não é engessado.
 seja utilizando uma action que faz isso ou atraves da instalacao de pacotes mesmo.


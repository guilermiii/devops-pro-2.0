existem varias maneiras de declarar variaveis.
a nivel de workflow
a nivel de job
a nivel de actions

para declarar é simples:
env:
  MINHA_ENV: "valor da env"

para utlizar disso, e reaproveitar em outras situações você tem que definir onde voce vai reaproveitar, se vai ser a nivel de workflow, job ou actions, declare a variavel logo a baixo de onde voce precisa reaproveitar ela.


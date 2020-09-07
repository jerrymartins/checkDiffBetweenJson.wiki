# CheckDiff

## Objetivo
Comparar dois Json's devolvendo os seguintes insights
* se forem iguais nada é retornado HTTP 201 NO_CONTENT
* se um dos json's for inválido é retornado HTTP 400 BAD_REQUEST
* se forem diferentes, são retornadas:
    * quais propriedades existem apenas na esquerda
    * quais propriedades existem apenas na direita
    * quais propriedades existem na esquerda e na direita mas com valores diferentes

## A requisição
Deve enviar um objeto contendo duas strings contendo json's codificados para base64

## A resposta
O resultado é um objeto contendo os insight's descritos no objetivo

## Realizando busca
É possível buscar o resultado de uma comparação feita anteriormente, neste caso 
são retornados os insight's juntamente com os json's enviados.

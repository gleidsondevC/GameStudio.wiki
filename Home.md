### Tipos de Valores

<details>
<summary> <b>FIXO</b>: Campo que não é necessário interpretar os dados (usar sempre o valor que ele possui) </summary>

   - Exemplo: `valor: "true"`
</details>

<details>
<summary> <b> ETAPA </b>: Campo que faz a referencia a etapa anterior ou gatilho (o back-end precisa interpretar) </summary>

- Exemplo: `valor: "1:projeto.nome"`
- Onde se divide por `:` o primeiro item e o index e o segundo e a entidade+propriedade
- Caso o valor informado seja `-1`, quer dizer que precisamos buscar do gatilho
- Exemplo utilizando campo customizado: `"valor": "-1:projeto.[cap_lead]"`

</details>

<details>
<summary> <b> DATA</b>: Objeto(json) contendo as informações sobre: </summary>


- quantity: numero inteiro
- mode: enum(string), day / month / year / weekday
- skipWeekend: valor boleano, se é para pular fins de semanas ou não.
- timeZone: string, fuso horário
- hour: string, hora da data formato 24h
- Exemplo:
```json
/*
- daqui a 10 semanas
- as 10:30 da manhã
- e para pular fins de semana (true)
- fuso horario: America/Sao_Paulo
*/
"valor": "{
  mode: "day" 
  quantity: 10,
  skipWeekend: true,
  timeZone: "America/Sao_Paulo",
  hour: "10:30:00",
}"
```
</details>
<details>
<summary> <b> HTML</b>: Usado para envio de e-mails ou qualquer coisa que necessite formatação html </summary>

  ```json
"valor": "
  <p>Olá, seu projeto foi <strong>atualizado</strong>.</p>
<p>Nome do projeto: <span class="etapa-anterior" data-etapa="-1:projeto.nome" data-index="1" data-label="Nome">
<span contenteditable="false"><span class="etapa-anterior-index">1</span><span class="etapa-anterior-label">
Nome</span></span></span></p>
<p><br></p>
<p style="padding-left: 1em;">Obrigado!</p>
"
```
- Onde todo tipo valor de **etapa anterior** e colocado entre `divs` com id `etapa` e entre `{{ }}` para o back saber quais dados ele precisa interpretar. (atualizar essa parte)
</details>



### Propriedades do Template
| Propriedade | Possiveis valores | Descrição |
| --- | --- | --- |
| tipo | acao, condicional | Determina o tipo do passo que sera executado, se é uma <b>condicional</b> haverá uma condição/exigência/requisito para que seja executada uma ação posterior. <br> Ou tipo <b>ação</b> que sera uma tarefa a ser executada que pode ser antecedida ou nao de uma condicional.  | 
| evento | projeto.criar, projeto.atualizar...	  |Dira qual a ação que sera executada naquele passo em especifico, por exemplo: Criar uma atividade(<b>atividade.criar</b>) ou apagar um projeto(<b>projeto.excluir</b>). Para visualizar todos os eventos verifique a seção de [ações](https://github.com/solarcorp/busBACK/wiki/Automatiza%C3%A7%C3%A3o#a%C3%A7%C3%B5es). |
| campos | vários | São os dados necessarios para criação de uma determinada ação baseado no seu respectivo evento,  por exemplo: caso o evento seja <b>cliente.criar</b>, obrigatoriamente deve-se informar os campos: <b>responsavel</b> e<b> nome</b>.Para visualizar todos os campos baseados nos seus eventos verifique a seção de [ações](https://github.com/solarcorp/busBACK/wiki/Automatiza%C3%A7%C3%A3o#a%C3%A7%C3%B5es) na coluna "Campos a serem informados." |  
| expressao | { condition, rules }| expressão que determinara as condições e regras que serão impostas em um passo do tipo condicional. |
| expressao.condition | AND, OR | a logica que as regras(rules) de uma expressão seguirão para validar uma condicional, segue o exemplo de uma expressão que possua as regras A e B. <br> <b> AND</b>: a condição sera cumprida caso as regras A <b> e</b> B forem verdadeiras <br> <b> OR</b>: A condição sera cumprida caso a regra A <b> ou</b> B forem verdadeiras. |
| expressao.rules | [{ key, type, operator, value }]|conjunto de propriedades que formam uma regra, onde é informadoa a chave(key) que é a posição e o dado que sera usado para fins de comparação, o tipo(type) de dado que sera verificado, o operador(operator) logico que sera usado para verificação, e o valor(value) que sera usado para comparação com a key informada. |
| expressao.rules.key | varios | Faz referencia ao elemento que sera utilizado como objeto de comparação, sua sintaxe é a seguinte -1:projeto.quantidadeProposta ( indice:Entidade + Propriedade) , essa sintaxe esta detalhada no topico de Tipos de Valores [Etapa](https://github.com/solarcorp/busBACK/wiki/Automatiza%C3%A7%C3%A3o#a%C3%A7%C3%B5es)|
| expressao.rules.type | varios | O tipo de dado que sera usado para o fim comparativo da regra de uma determinada condicional, seu valor ira variar a depender da key selecionada, caso seja uma comparação numerica sera type <b>number</b> e sera do tipo <b>select</b> caso for feito o uso de elementos com identificadores na comparação.|
| expressao.rules.operator | eq, ne, lt, lte...  [lista completa](https://github.com/solarcorp/busBACK/wiki/Automatiza%C3%A7%C3%A3o#condicionais)| Os operadores são utilizados para fazer a comparação dos valores de (key e value) usados na regra da expressão. <b>Exemplo</b>: key  <b>eq</b> value (key igual a value).|
| expressao.rules.value | varios | O valor que irá ser comparado com a key que será informada. O value pode assumir valores relacionados a quantidade como por exemplo: (Quantidade de propostas for maior que 5) onde o value seria o numeral "5". E tabem pode fazer referencia ao identificador de algum elemento, por exemplo: (Tipo de atividade for reunião) o value assumira o identificador numerico referente a "reunião"|
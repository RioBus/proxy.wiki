A API de acesso aos dados pode ser acessada pelos endereços web iniciados em [http://rest.riob.us](http://rest.riob.us)

#Endereços

##API v2

###/v2/search

Retorna uma lista com todos os ônibus acompanhados pelo serviço e fornecidos na última coleta de dados.

<table>
  <tr>
    <th colspan="3" align="left">Onibus</th>
  </tr>
  <tr>
    <td><b>Chave</b></td>
    <td><b>Tipo</b></td>
    <td><b>Conteúdo</b></td>
  </tr>
  <tr>
    <td>line</td>
    <td>String</td>
    <td>Código da linha do ônibus. Pode conter letras e números</td>
  </tr>
  <tr>
    <td>order</td>
    <td>String</td>
    <td>Código identificador do ônibus. Pode conter letras e números</td>
  </tr>
  <tr>
    <td>speed</td>
    <td>Integer</td>
    <td>Velocidade instantânea do ônibus no momento da coleta</td>
  </tr>
  <tr>
    <td>direction</td>
    <td>Integer</td>
    <td>Direção, medida em graus, para a qual o ônibus estava apontado no momento da coleta</td>
  </tr>
  <tr>
    <td>latitude</td>
    <td>Double</td>
    <td>Dado decimal da latitude (até 6 casas decimais) onde se encontrava o carro no momento da coleta</td>
  </tr>
  <tr>
    <td>longitude</td>
    <td>Double</td>
    <td>Dado decimal da longitude (até 6 casas decimais) onde se encontrava o carro no momento da coleta</td>
  </tr>
  <tr>
    <td>sense</td>
    <td>String</td>
    <td>Descrição do sentido do itinerário no qual o ônibus está se deslocando</td>
  </tr>
  <tr>
    <td>timeStamp</td>
    <td>String</td>
    <td>Data e horário, com precisão de segundos, do momento da coleta do dado no padrão ISODATE</td>
  </tr>
</table>

<table>
  <tr>
    <td><b>Saída</b></td>
    <td>Onibus[]</td>
  </tr>
</table>

###/v2/itinerary/:line (depreciado)

Retorna uma lista de dados do itinerário referente à linha descrita em ```line```.

<table>
  <tr>
    <th colspan="3" align="left">Itinerário</th>
  </tr>
  <tr>
    <td><b>Chave</b></td>
    <td><b>Tipo</b></td>
    <td><b>Conteúdo</b></td>
  </tr>
  <tr>
    <td>sequential</td>
    <td>Integer</td>
    <td>Número identificador de sequência ordenada de modo ascendente.</td>
  </tr>
  <tr>
    <td>line</td>
    <td>String</td>
    <td>Código da linha do ônibus. Pode conter letras e números</td>
  </tr>
  <tr>
    <td>description</td>
    <td>String</td>
    <td>Descrição do itinerário da linha.</td>
  </tr>
  <tr>
    <td>agency</td>
    <td>String</td>
    <td>Nome da agência responsável pela linha.</td>
  </tr>
  <tr>
    <td>shape</td>
    <td>Integer</td>
    <td>Identificador do shape.</td>
  </tr>
  <tr>
    <td>latitude</td>
    <td>Double</td>
    <td>Valor decimal da latitude onde se encontra o dado.</td>
  </tr>
  <tr>
    <td>longitude</td>
    <td>Double</td>
    <td>Valor decimal da longitude onde se encontra o dado.</td>
  </tr>
</table>

<table>
  <tr>
    <td><b>Entrada</b></td>
    <td>Código da linha</td>
  </tr>
  <tr>
    <td><b>Saída</b></td>
    <td>Itinerário[]</td>
  </tr>
</table>

###/v2/search/:platformId/:data (depreciado)

Realiza a busca filtrada pelo dados contido no trecho representado por ```data``` na URI. O campo ```platformId``` é um identificador de plataforma.

<table>
  <tr>
    <th colspan="3" align="left">Onibus</th>
  </tr>
  <tr>
    <td><b>Chave</b></td>
    <td><b>Tipo</b></td>
    <td><b>Conteúdo</b></td>
  </tr>
  <tr>
    <td>line</td>
    <td>String</td>
    <td>Código da linha do ônibus. Pode conter letras e números</td>
  </tr>
  <tr>
    <td>order</td>
    <td>String</td>
    <td>Código identificador do ônibus. Pode conter letras e números</td>
  </tr>
  <tr>
    <td>speed</td>
    <td>Integer</td>
    <td>Velocidade instantânea do ônibus no momento da coleta</td>
  </tr>
  <tr>
    <td>direction</td>
    <td>Integer</td>
    <td>Direção, medida em graus, para a qual o ônibus estava apontado no momento da coleta</td>
  </tr>
  <tr>
    <td>latitude</td>
    <td>Double</td>
    <td>Dado decimal da latitude (até 6 casas decimais) onde se encontrava o carro no momento da coleta</td>
  </tr>
  <tr>
    <td>longitude</td>
    <td>Double</td>
    <td>Dado decimal da longitude (até 6 casas decimais) onde se encontrava o carro no momento da coleta</td>
  </tr>
  <tr>
    <td>sense</td>
    <td>String</td>
    <td>Descrição do sentido do itinerário no qual o ônibus está se deslocando</td>
  </tr>
  <tr>
    <td>timeStamp</td>
    <td>String</td>
    <td>Data e horário, com precisão de segundos, do momento da coleta do dado no padrão ISODATE</td>
  </tr>
</table>

<table>
  <tr>
    <th colspan="3" align="left">platformId</th>
  </tr>
  <tr>
    <td><b>Valor</b></td>
    <td><b>Descrição</b></td>
  </tr>
  <tr>
    <td>1</td>
    <td>cliente web</td>
  </tr>
  <tr>
    <td>2</td>
    <td>cliente mobile</td>
  </tr>
  <tr>
    <td>3</td>
    <td>cliente legado</td>
  </tr>
  <tr>
    <td>>3</td>
    <td>outros clientes</td>
  </tr>
</table>

<table>
  <tr>
    <td><b>Entrada</b></td>
    <td>
		<i>platformId</i>: identificador de cliente<br>
		<i>data</i>: Código da linha
	</td>
  </tr>
  <tr>
    <td><b>Saída</b></td>
    <td>Onibus[]</td>
  </tr>
</table>


###/v2/log/dataprovider/:lines

Retorna um trecho do log de execução do serviço que coleta os dados no servidor externo, limitado pelo número de linhas definido em ```lines```.

<table>
  <tr>
    <td><b>Entrada</b></td>
    <td>Número de linhas de log a carregar do log</td>
  </tr>
  <tr>
    <td><b>Saída</b></td>
    <td>String</td>
  </tr>
</table>

###/v2/log/runtime/:lines

Retorna um trecho do log de tempo de execução das operações do servidor, limitado pelo número de linhas definido em ```lines```.

<table>
  <tr>
    <td><b>Entrada</b></td>
    <td>Número de linhas de log a carregar do log</td>
  </tr>
  <tr>
    <td><b>Saída</b></td>
    <td>String</td>
  </tr>
</table>

###/v2/log/server/:lines

Retorna um trecho do log de execução das operações do servidor, limitado pelo número de linhas definido em ```lines```.

<table>
  <tr>
    <td><b>Entrada</b></td>
    <td>Número de linhas de log a carregar do log</td>
  </tr>
  <tr>
    <td><b>Saída</b></td>
    <td>String</td>
  </tr>
</table>

##API v3
		
###/v3/itinerary/:line

Retorna os dados do itinerário referente à linha descrita em ```line```.

<table>
  <tr>
    <th colspan="3" align="left">Itinerário</th>
  </tr>
  <tr>
    <td><b>Chave</b></td>
    <td><b>Tipo</b></td>
    <td><b>Conteúdo</b></td>
  </tr>
  <tr>
    <td>line</td>
    <td>String</td>
    <td>Código da linha do ônibus. Pode conter letras e números</td>
  </tr>
  <tr>
    <td>description</td>
    <td>String</td>
    <td>Descrição do itinerário da linha.</td>
  </tr>
  <tr>
    <td>agency</td>
    <td>String</td>
    <td>Nome da agência responsável pela linha.</td>
  </tr>
  <tr>
    <td>spots</td>
    <td>PontoItinerário[]</td>
    <td>Lista de pontos localizados ao longo do trajeto do itinerário.</td>
  </tr>
</table>

<table>
  <tr>
    <th colspan="3" align="left">PontoItinerário</th>
  </tr>
  <tr>
    <td><b>Chave</b></td>
    <td><b>Tipo</b></td>
    <td><b>Conteúdo</b></td>
  </tr>
  <tr>
    <td>latitude</td>
    <td>Double</td>
    <td>Valor decimal da latitude onde se encontra o dado.</td>
  </tr>
  <tr>
    <td>longitude</td>
    <td>Double</td>
    <td>Valor decimal da longitude onde se encontra o dado.</td>
  </tr>
  <tr>
    <td>returning</td>
    <td>Boolean</td>
    <td>Identifica se o ponto faz parte do trajeto de ida ou volta.</td>
  </tr>
</table>

<table>
  <tr>
    <td><b>Entrada</b></td>
    <td>Código da linha</td>
  </tr>
  <tr>
    <td><b>Saída</b></td>
    <td>Itinerário</td>
  </tr>
</table>

###/v3/itinerary

Retorna uma lista com todos as linhas e as descrições de seus itinerários.

<table>
  <tr>
    <th colspan="3" align="left">Linha</th>
  </tr>
  <tr>
    <td><b>Chave</b></td>
    <td><b>Tipo</b></td>
    <td><b>Conteúdo</b></td>
  </tr>
  <tr>
    <td>line</td>
    <td>String</td>
    <td>Código da linha do ônibus. Pode conter letras e números</td>
  </tr>
  <tr>
    <td>description</td>
    <td>String</td>
    <td>Descrição do itinerário da linha.</td>
  </tr>
</table>

<table>
  <tr>
    <td><b>Saída</b></td>
    <td>Linha[]</td>
  </tr>
</table>

###/v3/search/:data

Realiza a busca filtrada pelo dados contido no trecho representado por ```data``` na URI.

<table>
  <tr>
    <th colspan="3" align="left">Onibus</th>
  </tr>
  <tr>
    <td><b>Chave</b></td>
    <td><b>Tipo</b></td>
    <td><b>Conteúdo</b></td>
  </tr>
  <tr>
    <td>line</td>
    <td>String</td>
    <td>Código da linha do ônibus. Pode conter letras e números</td>
  </tr>
  <tr>
    <td>order</td>
    <td>String</td>
    <td>Código identificador do ônibus. Pode conter letras e números</td>
  </tr>
  <tr>
    <td>speed</td>
    <td>Integer</td>
    <td>Velocidade instantânea do ônibus no momento da coleta</td>
  </tr>
  <tr>
    <td>direction</td>
    <td>Integer</td>
    <td>Direção, medida em graus, para a qual o ônibus estava apontado no momento da coleta</td>
  </tr>
  <tr>
    <td>latitude</td>
    <td>Double</td>
    <td>Dado decimal da latitude (até 6 casas decimais) onde se encontrava o carro no momento da coleta</td>
  </tr>
  <tr>
    <td>longitude</td>
    <td>Double</td>
    <td>Dado decimal da longitude (até 6 casas decimais) onde se encontrava o carro no momento da coleta</td>
  </tr>
  <tr>
    <td>sense</td>
    <td>String</td>
    <td>Descrição do sentido do itinerário no qual o ônibus está se deslocando</td>
  </tr>
  <tr>
    <td>timeStamp</td>
    <td>String</td>
    <td>Data e horário, com precisão de segundos, do momento da coleta do dado no padrão ISODATE</td>
  </tr>
</table>

<table>
  <tr>
    <td><b>Entrada</b></td>
    <td>Lista de linhas ou códigos de carros separados por vírgula</td>
  </tr>
  <tr>
    <td><b>Header</b></td>
    <td>user-agent - identificador do cliente que está fazendo a requisição</td>
  </tr>
  <tr>
    <td><b>Saída</b></td>
    <td>Onibus[]</td>
  </tr>
</table>


###/v3/busstop/:line

Realiza a busca pelos pontos de parada dos ônibus filtrada pela linha contida no trecho representado por ```line``` na URI.

<table>
  <tr>
    <th colspan="3" align="left">PontoOnibus</th>
  </tr>
  <tr>
    <td><b>Chave</b></td>
    <td><b>Tipo</b></td>
    <td><b>Conteúdo</b></td>
  </tr>
  <tr>
    <td>line</td>
    <td>String</td>
    <td>Código da linha do ônibus. Pode conter letras e números</td>
  </tr>
  <tr>
    <td>description</td>
    <td>String</td>
    <td>Descrição do itinerário da linha.</td>
  </tr>
  <tr>
    <td>agency</td>
    <td>String</td>
    <td>Nome da agência responsável pela linha.</td>
  </tr>
  <tr>
    <td>spots</td>
    <td>PontoParada[]</td>
    <td>Lista de pontos localizados ao longo do trajeto do itinerário.</td>
  </tr>
</table>

<table>
  <tr>
    <th colspan="3" align="left">PontoParada</th>
  </tr>
  <tr>
    <td><b>Chave</b></td>
    <td><b>Tipo</b></td>
    <td><b>Conteúdo</b></td>
  </tr>
  <tr>
    <td>latitude</td>
    <td>Double</td>
    <td>Valor decimal da latitude onde se encontra o dado.</td>
  </tr>
  <tr>
    <td>longitude</td>
    <td>Double</td>
    <td>Valor decimal da longitude onde se encontra o dado.</td>
  </tr>
  <tr>
    <td>sequential</td>
    <td>Integer</td>
    <td>Número identificador de sequência ordenada de modo ascendente.</td>
  </tr>
</table>

<table>
  <tr>
    <td><b>Entrada</b></td>
    <td>Código da linha</td>
  </tr>
  <tr>
    <td><b>Saída</b></td>
    <td>PontoOnibus</td>
  </tr>
</table>
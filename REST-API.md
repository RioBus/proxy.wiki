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
    <td>Float</td>
    <td>Dado decimal da latitude (até 6 casas decimais) onde se encontrava o carro no momento da coleta</td>
  </tr>
  <tr>
    <td>longitude</td>
    <td>Float</td>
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

###/v2/log/dataprovider/:lines

Retorna um trecho do log de execução do serviço que coleta os dados no servidor externo, limitado pelo número de linhas definido em ```lines```.
WIP

###/v2/itinerary/:line

Retorna uma lista de dados do itinerário referente à linha descrita em ```line```.
WIP

###/v2/log/runtime/:lines

Retorna um trecho do log de tempo de execução das operações do servidor, limitado pelo número de linhas definido em ```lines```.
WIP

###/v2/search/:platformId/:data

Realiza a busca filtrada pelo dados contido no trecho representado por ```data``` na URI. O campo ```platformId``` é um identificador de plataforma.
WIP

###/v2/log/server/:lines

Retorna um trecho do log de execução das operações do servidor, limitado pelo número de linhas definido em ```lines```.
WIP

##API v3
		
###/v3/itinerary/:line

Retorna os dados do itinerário referente à linha descrita em ```line```.
WIP

###/v3/itinerary

Retorna uma lista com todos as linhas e as descrições de seus itinerários.
WIP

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
    <td>Float</td>
    <td>Dado decimal da latitude (até 6 casas decimais) onde se encontrava o carro no momento da coleta</td>
  </tr>
  <tr>
    <td>longitude</td>
    <td>Float</td>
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
    <td>userAgent - identificador do cliente</td>
  </tr>
  <tr>
    <td><b>Saída</b></td>
    <td>Onibus[]</td>
  </tr>
</table>

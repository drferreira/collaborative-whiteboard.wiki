O sistema CW possibilidade que clientes consumam dados sobre o Quadro disponivel através de um socket próprio. 

# Como consumir?

_JAVASCRIPT_

**Conexão** <br />
> `socket = new WebSocket('ws://www.example.com:8000/cw/whiteboard');`


**Registrar** <br />

>     `socket.onclose = function (evt) {`
>            // Ação ao Socket Fechar
>     `};`

>     `socket.onerror = function (evt) {`
>           // Ação ao Socket apresentar Erro
>     `};`

>     `socket.onmessage = function (evt) {`
>         // Ação ao Socket receber atualização
>     `};`

*JSon** <br />


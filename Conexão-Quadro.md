O sistema CW possibilidade que clientes consumam dados sobre o Quadro disponivel através de um socket próprio. 

# Como consumir?

_JAVASCRIPT_

**Conexão** <br />
```javascript
 `socket = new WebSocket('ws://www.example.com:8000/cw/whiteboard');`
```


**Registrar** <br />
```javascript
     `socket.onclose = function (evt) {`
            // Ação ao Socket Fechar
     `};`

     `socket.onerror = function (evt) {`
           // Ação ao Socket apresentar Erro
     `};`

     `socket.onmessage = function (evt) {`
         // Ação ao Socket receber atualização
     `};`
```
**JSon** <br />

```json
{
  "stages": [
    {
      "stories": [
        {
          "tasks": [
            {
              "code": "NOME DO PROJETO-ARE-1-2",
              "estimatedTime": "Jan 1, 1970 5:00:00 AM",
              "subject": "Assunto da Tarefa",
              "profilePicture": "iVbai3NDh3515usdN3dnio1sbudas12oubybd",
              "description": "Descrição da Tarefa",
              "taskStatus": {
                "value": "BUSY",
                "date": "Aug 6, 2015 12:50:28 PM",
                "username": "Diogo Ferreira"
              }
            },
            {
              "code": "NOME DO PROJETO-ARE-1-4",
              "estimatedTime": "Jan 1, 1970 11:00:00 AM",
              "subject": "Assunto da Tarefa",
              "profilePicture": "iVbai3NDh3515usdN3dnio1sbudas12oubybd",
              "description": "\u003cfont face\u003d\"Arial, Verdana\"\u003e\u003cspan style\u003d\"font-size: 13.3333330154419px;\"\u003eDescrição da Tarefa\u003c/span\u003e\u003c/font\u003e",
              "taskStatus": {
                "value": "FROZEN",
                "date": "Aug 6, 2015 12:50:52 PM",
                "username": "Diogo Ferreira"
              }
            },
            {
              "code": "NOME DO PROJETO-ARE-1-1",
              "estimatedTime": "Jan 1, 1970 6:00:00 AM",
              "subject": "Assunto da Tarefa",
              "profilePicture": "iVbai3NDh3515usdN3dnio1sbudas12oubybd",
              "description": "Descrição da Tarefa",
              "taskStatus": {
                "value": "AVAILABLE",
                "date": "Aug 6, 2015 12:49:34 PM",
                "username": "Diogo Ferreira"
              }
            },
            {
              "code": "NOME DO PROJETO-ARE-1-3",
              "estimatedTime": "Jan 1, 1970 12:00:00 PM",
              "subject": "Assunto da Tarefa",
              "profilePicture": "iVbai3NDh3515usdN3dnio1sbudas12oubybd",
              "description": "\u003cfont face\u003d\"Arial, Verdana\"\u003e\u003cspan style\u003d\"font-size: 13.3333330154419px;\"\u003eDescrição da Tarefa\u003c/span\u003e\u003c/font\u003e",
              "taskStatus": {
                "value": "FINALIZED",
                "date": "Aug 6, 2015 12:50:41 PM",
                "username": "Diogo Ferreira"
              }
            }
          ],
          "code": "NOME DO PROJETO-ARE-1",
          "branch": "NOME DO PROJETO-ARE-1",
          "storyPoints": 1,
          "priority": 1,
          "creationDate": "Aug 6, 2015 12:49:05 PM",
          "subject": "Assunto da Estoria",
          "description": "Descrição da estoria",
          "wikiPage": ""
        }
      ],
      "name": "Estagio",
      "position": 0
    }
  ],
  "updateDate": "Aug 6, 2015 12:52:48 PM"
}
```
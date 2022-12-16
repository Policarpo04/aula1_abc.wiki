nome_ficheiro_lista_de_eventos = "lista_de_eventos.pk" com este código criamos uma lista para todos os eventos que se vão realizar neste site
```
def cria_evento():
```
aqui com este **código** criamos um novo evento para o usuário usufruir

nome_evento = input("Nome do evento ") possibilitamos a visibilidade do nome do evento

artista = input("Artista ") possibilita a vista do artista participante do evento

sala = input(" PVP do bilhete" )) = preço do bilhete

return {"Artista ":artista, "Sala ":sala, "Nome do evento ": nome_evento, "PVP do bilhete": pvp} = demonstra ao usuário alguns dos detalhes do evento

def imprime_lista_de_eventos(lista_de_eventos):
    imprime_lista(cabecalho="Lista de Eventos", lista=Lista_de_eventos)   = estes códigos permitem que o 
                                                                            usuário veja toda a lista de 
                                                                            eventos disponiveis no nosso 
                                                                            site e o respetivo cabeçalho
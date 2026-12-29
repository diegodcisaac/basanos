# Testes

Feitos em 27/12/2026, com 22 pedidos e 83 respostas. Cada resposta veio de uma IA nova, que recebia só a skill e o pedido, ou só o pedido. As respostas esperadas foram escritas antes.

## O resultado, em uma linha

A skill não fez a IA acertar mais. Fez a IA responder com metade do texto, em um formato que se compara, e a versão final foi a preferida em 6 de 8 comparações às cegas.

## As quatro versões

| Versão | O que aconteceu | O que mudou depois |
|---|---|---|
| 1 | Mesmas fontes e conclusões da IA sozinha, com mais texto | Seis graus, teste das palavras acrescentadas, resposta curta |
| 2 | Mesmas conclusões, com bem menos texto. Em dois casos, trocou a frase da pessoa por um dado de outro assunto | Ordem para escolher a frase: o mesmo dado primeiro |
| 3 | Perdeu às cegas: preferida em 1 de 6 e pior em 3 de 6. Curta demais, com frases que serviam para qualquer empresa | Dois blocos: o primeiro resolve sozinho, o segundo ajuda a defender |
| 4 | Preferida em 6 de 8, com pedidos novos. Nunca foi a pior | É a publicada, com três ajustes depois dos testes |

## A comparação às cegas da versão 4

Dois juízes, também IA, leram três respostas por pedido, sem saber quem escreveu: com a skill, sem a skill e sem a skill com um pedido de "responda curto, com uma frase e a fonte".

| Pedido | Juiz 1 preferiu | Juiz 2 preferiu |
|---|---|---|
| "Campanhas emocionais são duas vezes mais lucrativas" | com a skill | sem a skill |
| "Ninguém se importaria se 75% das marcas desaparecessem" | com a skill | sem a skill |
| "O Brasil é o país que mais segue influenciadores no mundo" | com a skill | com a skill |
| Trecho de proposta com três números | com a skill | com a skill |

Tamanho médio nos três pedidos de uma frase: 209 palavras com a skill, 431 sem. O pedido de resposta curta deu cerca de 110 palavras e foi o pior em 6 das 8.

## A nota se repete?

| Frase | Vezes | Notas |
|---|---|---|
| Regra dos 95% | 4 | distorcida, nas quatro |
| Marcas que perdem dinheiro com TV | 3 na versão 2, 3 na 3 | duas distorcidas e uma com recorte; depois, três distorcidas |
| Marca que para de anunciar perde participação | 3 | indício, nas três |
| "As mulheres decidem 80% das compras" | 3 | sem origem, nas três |
| Internet e TV aberta | 6 | quatro firmes e duas com recorte |
| 75% das marcas | 3 | dois indícios e uma distorcida |

O veredito de usar ou não usar a frase como está escrita não mudou entre repetições da mesma versão, exceto na frase das marcas que perdem dinheiro com TV, na versão 2. O grau exato oscilou entre vizinhos.

## Onde ela falha

- **Comparou duas medidas do mesmo relatório.** Na frase dos 75%, pôs lado a lado o número global de marcas que "poderiam sumir" e um índice de indiferença por país. O glossário do relatório avisa que o índice de apego por país não é o número de marcas que poderiam sumir, e não define a "indiferença". Sem definição, não dá para tratar as duas como a mesma conta. Achamos isso abrindo a fonte. A skill ganhou um aviso, e mesmo assim repetiu o contraste no teste seguinte, agora dizendo que era leitura dela.
- **A fronteira entre firme e com recorte é mole.**
- **Sem acesso às páginas, ela para.** Em seis testes com a versão 4, o limite de leitura acabou no meio. Ela disse o que não leu e, em três, segurou a nota ou a marcou como provisória. É o comportamento que queríamos, e deixa a resposta incompleta.
- **Nem sempre abre o painel oficial.** Às vezes chega ao dado por uma notícia que o cita.

## Limites destes testes

- São poucos pedidos, escolhidos por quem fez a skill.
- A IA sem a skill talvez tenha respondido melhor do que em uma conversa comum. O ambiente trazia regras de rigor com fontes, que pedimos para ignorar, e não há como garantir que ela ignorou.
- Usamos um só modelo, dos mais capazes. Em modelos menores, pode ser diferente.
- Os juízes são IA e podem preferir o mesmo tipo de texto.
- No pedido dos influenciadores, as respostas com a skill foram refeitas, porque o limite de leitura tinha acabado. A resposta curta usada na comparação foi feita com esse limite.
- No trecho de proposta, os dois juízes leram a mesma resposta com a skill. A segunda, interrompida pelo limite de leitura, não foi julgada.
- Os três ajustes finais não passaram por nova comparação às cegas.
- Não testamos se a skill é acionada sozinha nos momentos certos.

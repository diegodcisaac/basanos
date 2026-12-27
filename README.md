<picture>
  <source media="(prefers-color-scheme: dark)" srcset="assets/banner-pt-dark.jpg">
  <img src="assets/banner-pt.jpg" alt="Banner. À esquerda, o nome Básanos e a frase: A IA confere a estatística, dá uma nota e devolve a frase que dá para dizer. À direita, a ursa Chocolat esfrega uma moeda de ouro em uma pedra preta, e fica um traço dourado">
</picture>

# Básanos: grau de evidência

**Confira a estatística antes de ela virar argumento, saiba o quanto ela se sustenta e saia com a frase que dá para dizer na reunião.**

[English version](README.en.md)

Serve para quem apresenta números: estrategistas, planejadores, gerentes de marketing, donos de negócio. Você cola uma frase, um slide ou um trecho de proposta. A IA procura quem mediu, lê o que foi medido, dá uma nota em palavras e devolve a frase corrigida com o rodapé.

Uma skill é um conjunto de instruções que ensina a IA a fazer um trabalho.

## Por que Básanos

Em grego antigo, *básanos* era a pedra de toque: riscava-se o ouro nela, e a marca mostrava se ele era puro. Depois a palavra passou a dizer qualquer teste de autenticidade. Ela também nomeou o interrogatório sob tortura, e esse sentido fica fora daqui. A ligação com números é interpretação nossa: antes de repetir uma estatística, risque na pedra.

## Experimente

Copie um destes e complete com o seu caso:

- "Posso usar esta estatística? [frase]"
- "De onde saiu este número? [frase]"
- "Confere este slide antes da reunião: [texto]"
- "Este estudo prova isso mesmo? [link e frase]"

Antes de enviar, tire nomes de clientes, valores e o que for confidencial. A IA precisa de busca na web ligada. Sem ela, a skill não dá nota.

## Os seis graus

| Grau | O que quer dizer | Na reunião |
|---|---|---|
| **Firme** | A medida é boa, e a frase não diz mais do que ela | Afirme |
| **Com recorte** | Vale para um grupo, lugar ou época que a frase esconde | Afirme com o recorte junto |
| **Indício** | A medida é fraca para o que a frase conclui, ou os estudos se contradizem | Diga "há sinais de que" |
| **Distorcida** | A origem existe e diz outra coisa | Não use. Use o que a origem diz |
| **Sem origem** | Ninguém mostra a medida | Não use. Pode até ser verdade |
| **Contrariada** | Uma medida boa mostra o oposto | Não use, e avise quem usa |

O teste que separa "com recorte" de "distorcida": dá para consertar só acrescentando palavras? Se precisa trocar o número, o verbo ou a coisa medida, a frase está distorcida.

## Veja funcionando

> **A frase:** "Em qualquer momento, 95% dos compradores B2B não estão no mercado."
>
> **Distorcida.** Os 95% são uma conta ilustrativa, por trimestre, e não uma medição dos compradores B2B.
>
> **Pode dizer:** "Se o cliente troca de fornecedor a cada cinco anos, só uns 5% trocam em cada trimestre. Os outros vão escolher depois."
>
> **Rodapé:** estimativa de John Dawes, Ehrenberg-Bass, maio de 2021, para o instituto B2B do LinkedIn. Sem amostra.

Leia as conferências inteiras, com as fontes:

- [A regra dos 95%](skills/basanos/exemplos/regra-95-5.md): uma conta de exemplo que virou lei
- ["As mulheres decidem 80% das compras"](skills/basanos/exemplos/mulheres-80.md): um número sem dono
- [Internet e TV aberta](skills/basanos/exemplos/internet-e-tv.md): uma frase verdadeira, com um limite
- [Um trecho de proposta](skills/basanos/exemplos/trecho-de-proposta.md): três números e uma conclusão solta

## O que você recebe

<img src="assets/chocolat-cena.jpg" alt="Chocolat, sentada atrás de uma pedra preta e comprida, com riscos cinza e dourados, ergue uma moeda de ouro. À esquerda, um monte de moedas cinza">

1. O grau da frase do jeito que ela está escrita.
2. Uma frase de até 25 palavras que se sustenta, com o grau dela.
3. O rodapé: quem mediu, quantos, onde, quando e quem pagou, com link.
4. O que mudou no caminho entre o estudo e a frase.
5. A pergunta mais difícil que vão fazer, com a resposta.
6. O que ficou sem conferir.

## O que os testes mostraram

Uma IA boa já acha a maior parte das fontes sem a skill. Nos nossos testes, ela chegou quase sempre às mesmas conclusões.

O que muda é a entrega. A versão final foi a preferida em 6 de 8 comparações às cegas com frases que a skill ainda não tinha visto, usando cerca de metade das palavras. A amostra é pequena, e os juízes eram outra IA. As versões que perderam, os erros e os limites estão em [TESTES.md](TESTES.md).

## O que ela não faz

- **Não garante que a nota está certa.** Abra a fonte antes de levar para uma decisão cara.
- **Não chama de falso o que ela não achou.** "Sem origem" fala da busca.
- **Não confere boato, foto nem notícia política.** Há skills próprias para isso, citadas em [CREDITOS.md](CREDITOS.md).
- **Não faz pesquisa do zero** nem procura fontes para enfeitar um texto.

## Instalação

### No aplicativo Claude, sem terminal

1. Nesta página, clique em **Code**, depois em **Download ZIP**, e descompacte o arquivo.
2. Abra a pasta `skills` e compacte a pasta `basanos` que está dentro dela.
3. No Claude, abra **Plugins**, clique em **Add** e em **Upload plugin**, e envie o arquivo. Se o seu menu mostrar **Customize**, vá em Skills, clique em **+**, em **Create skill** e em **Upload a skill**.
4. Abra uma conversa e cole a sua frase.

A execução de código precisa estar ligada nas configurações. Se o menu estiver diferente, veja a [ajuda oficial](https://support.claude.com/en/articles/12512180-use-skills-in-claude).

### No Claude Code

```
/plugin marketplace add diegodcisaac/basanos
/plugin install basanos@basanos
```

### Em outros agentes, com terminal

```bash
npx skills add diegodcisaac/basanos -g
```

Precisa do [Node.js](https://nodejs.org) 22.20 ou mais novo. O `-g` instala para todos os seus projetos.

## Quando usar outra

| Você quer | Use |
|---|---|
| Saber se uma frase ou um slide se sustenta | Esta |
| Pesquisar um assunto inteiro, com várias perguntas | [Argos](https://github.com/diegodcisaac/argos) |
| Entender o problema e decidir a ideia central da marca | [Estratégia Skills](https://github.com/diegodcisaac/estrategia-skills) |
| Achar tensões em pesquisas e entrevistas | [Tension Mining](https://github.com/diegodcisaac/tension-mining) |

## Créditos

A base são os protocolos de pesquisa que deram origem ao Argos. Dar nota à fonte e à informação separadamente, seguir a citação até a origem e ordenar estudos por força já são práticas conhecidas. As fontes estão em [CREDITOS.md](CREDITOS.md).

Encontrou um erro? [Abra uma issue](https://github.com/diegodcisaac/basanos/issues). As mudanças estão no [histórico de versões](CHANGELOG.md).

## Autor

<img src="assets/chocolat.png" align="right" width="120" alt="Chocolat, uma ursa marrom com uma pequena flor branca junto à orelha">

Feito por [Diego Isaac](https://diegoisaac.com.br), estrategista de marcas explorando a IA, com a ajuda da Chocolat, a assistente pessoal de IA que aparece nas imagens desta página.

## Licença

[MIT](LICENSE).

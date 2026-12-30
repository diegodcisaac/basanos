<picture>
  <source media="(prefers-color-scheme: dark)" srcset="assets/banner-pt-dark.jpg">
  <img src="assets/banner-pt.jpg" alt="Banner. À esquerda, o nome Básanos e a frase: A IA verifica a estatística, atribui um grau e entrega a formulação que a evidência sustenta. À direita, a ursa Chocolat esfrega uma moeda de ouro em uma pedra preta, e fica um traço dourado">
</picture>

# Básanos: grau de evidência

**Verifique a origem e a solidez de uma estatística antes de usá-la como argumento e receba a formulação que a evidência sustenta.**

[English version](README.en.md)

O Básanos atende quem apresenta números: estrategistas, planejadores, gerentes de marketing e donos de negócio. Envie uma frase, um slide ou um trecho de proposta. A IA identifica quem mediu, lê o que foi medido, classifica a afirmação em um de seis graus e devolve a frase corrigida, com a nota de rodapé.

O formato é o de uma skill, um pacote de instruções que orienta um agente de IA na execução de um método.

## Os seis graus

A classificação avalia a frase como ela está escrita.

| Grau | Significado | Na apresentação |
|---|---|---|
| **Firme** | A medição é sólida e sustenta tudo o que a frase afirma | Afirme |
| **Com recorte** | O dado vale para um grupo, um lugar ou um período que a frase omite | Afirme e declare o recorte |
| **Indício** | A medição é fraca para a conclusão, ou os estudos se contradizem | Escreva "há sinais de que" |
| **Distorcida** | A fonte existe e afirma outra coisa | Não use. Cite o que a fonte afirma |
| **Sem origem** | A busca não localizou quem mediu | Não use, ainda que a afirmação possa ser verdadeira |
| **Contrariada** | Uma medição sólida indica o oposto | Não use e avise quem usa |

Um teste separa "com recorte" de "distorcida". Se a frase se corrige apenas com o acréscimo de palavras, falta o recorte. Se a correção exige trocar o número, o verbo ou o objeto medido, a frase está distorcida.

## Exemplo

> **A frase:** "Em qualquer momento, 95% dos compradores B2B não estão no mercado."
>
> **Distorcida.** Os 95% são uma conta ilustrativa, por trimestre, e não uma medição dos compradores B2B.
>
> **Pode dizer:** "Se o cliente troca de fornecedor a cada cinco anos, só uns 5% trocam em cada trimestre. Os outros vão escolher depois."
>
> **Rodapé:** estimativa de John Dawes, Ehrenberg-Bass, maio de 2021, para o instituto B2B do LinkedIn. Sem amostra.

As verificações completas, com as fontes:

- [A regra dos 95%](skills/basanos/exemplos/regra-95-5.md): um cálculo ilustrativo citado como lei de mercado
- ["As mulheres decidem 80% das compras"](skills/basanos/exemplos/mulheres-80.md): um número sem medição identificada
- [Internet e TV aberta](skills/basanos/exemplos/internet-e-tv.md): uma afirmação verdadeira, com um limite
- [Um trecho de proposta](skills/basanos/exemplos/trecho-de-proposta.md): três números e uma conclusão sem sustentação

## Entregas

<img src="assets/chocolat-cena.jpg" alt="Chocolat, sentada atrás de uma pedra preta e comprida, com riscos cinza e dourados, ergue uma moeda de ouro. À esquerda, um monte de moedas cinza">

1. O grau da frase original.
2. Uma formulação de até 25 palavras que a evidência sustenta, com o grau correspondente.
3. A nota de rodapé: quem mediu, amostra, local, data e financiador, com link.
4. O que mudou entre o estudo e a frase.
5. A objeção mais difícil que a afirmação deve receber, com a resposta.
6. O que ficou sem verificação.

## Como usar

Descreva o seu caso à IA ou adapte um destes pedidos:

- "Posso usar esta estatística? [frase]"
- "De onde saiu este número? [frase]"
- "Confere este slide antes da reunião: [texto]"
- "Este estudo prova isso mesmo? [link e frase]"

A busca na web precisa estar ativada na IA. Sem ela, a skill não atribui grau. Antes de enviar o material, remova nomes de clientes, valores e informações confidenciais.

## Resultados dos testes

Um bom modelo de IA localiza a maior parte das fontes sem a skill. Nos nossos testes, ele chegou quase sempre às mesmas conclusões.

A diferença está na entrega. A versão final foi a preferida em 6 de 8 comparações às cegas, com frases inéditas para a skill e cerca de metade das palavras. A amostra é pequena, e os juízes eram outra IA. O arquivo [TESTES.md](TESTES.md) registra as versões que perderam, os erros e os limites.

## Limites

- **O grau atribuído pode estar errado.** Abra a fonte antes de uma decisão de alto custo.
- **"Sem origem" descreve o resultado da busca.** A classificação não declara a afirmação falsa.
- **Boatos, fotos e notícias políticas estão fora do escopo.** O arquivo [CREDITOS.md](CREDITOS.md) indica skills próprias para isso.
- **A skill verifica afirmações existentes.** Ela não faz pesquisa do zero nem procura fontes para ornamentar um texto.

## Instalação

### No aplicativo Claude, sem terminal

1. Nesta página, clique em **Code** e em **Download ZIP**. Descompacte o arquivo.
2. Abra a pasta `skills` e compacte a pasta `basanos`, que está dentro dela.
3. No Claude, abra **Plugins**, clique em **Add** e em **Upload plugin** e envie o arquivo compactado. Se o menu exibir **Customize**, acesse Skills, clique em **+**, em **Create skill** e em **Upload a skill**.
4. Inicie uma conversa e envie a frase.

A execução de código precisa estar ativada nas configurações. Se o menu for diferente, consulte a [ajuda oficial](https://support.claude.com/en/articles/12512180-use-skills-in-claude).

### No Claude Code

```
/plugin marketplace add diegodcisaac/basanos
/plugin install basanos@basanos
```

### Em outros agentes, com terminal

```bash
npx skills add diegodcisaac/basanos -g
```

Requer [Node.js](https://nodejs.org) 22.20 ou superior. A opção `-g` instala a skill para todos os projetos.

## Skills relacionadas

| Objetivo | Skill |
|---|---|
| Verificar se uma frase ou um slide se sustenta | Básanos |
| Pesquisar um assunto inteiro, com várias perguntas | [Argos](https://github.com/diegodcisaac/argos) |
| Entender o problema e definir a ideia central da marca | [Estratégia Skills](https://github.com/diegodcisaac/estrategia-skills) |
| Identificar tensões em pesquisas e entrevistas | [Tension Mining](https://github.com/diegodcisaac/tension-mining) |

## Origem do nome

Em grego antigo, *básanos* era a pedra de toque: riscava-se o ouro nela, e a marca indicava se ele era puro. A palavra passou depois a designar qualquer teste de autenticidade. Também nomeou o interrogatório sob tortura, sentido que não adotamos aqui. A aplicação a estatísticas é interpretação nossa.

## Créditos

O método parte dos protocolos de pesquisa que deram origem ao Argos. Avaliar a fonte e a informação separadamente, seguir a citação até a origem e ordenar estudos por força são práticas já conhecidas. As fontes estão em [CREDITOS.md](CREDITOS.md).

Para apontar um erro, [abra uma issue](https://github.com/diegodcisaac/basanos/issues). As mudanças estão no [histórico de versões](CHANGELOG.md).

## Autor

<img src="assets/chocolat.png" align="right" width="120" alt="Chocolat, uma ursa marrom com uma pequena flor branca junto à orelha">

[Diego Isaac](https://diegoisaac.com.br) é estrategista de marcas e desenvolve skills de IA para estratégia, marca e comunicação. A Chocolat, sua assistente pessoal de IA, colaborou no projeto. O conto [A ursa que sabia o norte e quis saber o destino](https://diegoisaac.com.br/chocolat.html) imagina como essa parceria começou.

## Licença

[MIT](LICENSE).

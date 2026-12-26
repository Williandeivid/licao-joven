# A HQ da semana — a receita

Uma página de quadrinhos por lição, gerada no Gemini, que resume a semana
inteira. Serve para dois lugares: o sábado do app (depois do resumo) e o post
do Instagram.

Isto aqui é a receita fixa. Mudou alguma coisa? Muda aqui também, senão a
décima terceira semana não vai parecer irmã da primeira.

## O que decide o conteúdo (nada é chutado)

Tudo sai do texto oficial da semana, em
`https://raw.githubusercontent.com/Adventech/sabbath-school-lessons/stage/src/pt/<trimestre>/<NN>/<DD>.md`:

- **A palavra da semana** está na QUARTA-FEIRA, no fim da "Redesemântica",
  depois de "agora é a sua vez de expressar o que faz sentido para você:".
  Nunca invente: a da semana das trombetas é ORAÇÃO, não "trombetas".
- **A pergunta do último quadro** sai do "Pense" (entre crases) ou do
  "Diálogo aberto" de sábado.
- **As cenas** saem dos nomes que dominam o texto da semana. O script
  `extrair-detalhes.js` conta as menções e mostra quem manda na semana.

## O registro das legendas

O público tem de 20 a 25 anos. A imagem já mostra o que aconteceu, então a
legenda diz **o que aquilo custou**, não o que está desenhado.

- Duas batidas curtas, com um contraste no meio.
- **No máximo 9 palavras.** Acima disso o gerador começa a errar letra.
- Sem exclamação, sem moral da história, sem pergunta — exceto no último quadro.
- O primeiro quadro continua narrativo, para situar quem não conhece a história.
- A referência bíblica não entra na legenda: vira etiqueta pequena no canto.

Descritivo (não):  "Ele recusa as iguarias do rei (Dn 1:8)"
Reflexivo (sim):   "A pressão não veio como ameaça. Veio como convite."

## O prompt que funcionou

Mande **tudo em uma linha só**: no Gemini, cada quebra de linha envia a
mensagem e parte o pedido no meio.

> Página de HQ americana moderna, estilo Marvel e DC: diagramação dinâmica com
> quadros de tamanhos bem diferentes e inclinados em diagonal, alguns se
> sobrepondo levemente, calhas brancas irregulares, um quadro splash grande
> dominando o alto da página e um quadro largo fechando embaixo; ângulos de
> câmera dramáticos: contra-plongée extremo olhando de baixo para cima, close
> fechado em rostos e mãos, plano aberto épico; entintagem forte com linhas
> grossas, sombras pesadas, luz volumétrica, raios de luz, partículas no ar,
> cores saturadas na paleta violeta e índigo com verde-limão e rosa. Vertical
> 4:5, 1080 x 1350. Faixa de título no topo: <TÍTULO DA LIÇÃO>. Faixa estreita
> no rodapé: PALAVRA DA SEMANA: <PALAVRA DA QUARTA>. Seis quadros com estas
> legendas exatas em português, acentuação correta, letra bem legível, uma
> legenda por quadro, sem mudar nenhuma palavra: 1, <...>; 2, <...>; 3, <...>;
> 4, <...>; 5, <...>; 6, <a pergunta>. As cenas: 1, <...>; ... ; 6, um jovem
> brasileiro de hoje, uns 23 anos, moletom, celular na mão abaixada, olhando
> DIRETO para o leitor, quebrando a quarta parede, luz de tela no rosto.
> Sem rosto de Jesus, sem balões de fala, sem nenhum texto além dos que listei.

## Armadilhas já pagas

- **A imagem anterior gruda na nova.** Se a conversa já tem uma ilustração, o
  Gemini cola ela por cima dos quadros. Exija: "tudo DENTRO dos quadros, nada
  flutuando sobre eles".
- **Legenda repetida.** Ele às vezes repete a legenda de um quadro em outro.
  Confira as seis antes de aceitar.
- **O rosto muda de quadro para quadro.** Para as 13 semanas parecerem uma
  série, fixe uma imagem de referência do personagem e reenvie toda semana.
- **O botão de baixar do Gemini não salva** (pelo menos no Chrome daqui). Baixe
  pela própria página, desenhando a imagem num canvas e clicando num link com
  `download` — é o que o roteiro faz.
- **O tamanho sai 896 x 1120**, não 1080 x 1350. A proporção 4:5 está certa,
  mas a resolução é menor que a do Instagram: amplie para 1080 de largura
  antes de postar.

## Onde ficam os arquivos

`artes/hq-semana-NN.png` (original do Gemini) e
`artes/hq-semana-NN-feed.jpg` (1080 x 1350, para postar).

## Quando o trimestre vira

As imagens de um trimestre só valem enquanto ele está no ar. Virou o
trimestre, as do anterior saem — senão o `index.html` engorda a cada três
meses e o app fica pesado para quem tem celular simples.

A regra, na prática:

1. Ao registrar o trimestre novo, apague `artes/hq-semana-*` do trimestre que
   saiu e as referências a elas no app.
2. **As lições antigas continuam abrindo** — o app mantém os trimestres
   passados na lista. Então, quando não existir imagem para a lição, o ícone
   de imagem simplesmente **não aparece**, em vez de mostrar um quadrado
   quebrado. Lição sem imagem é um estado normal, não um defeito.
3. O que já foi publicado no Instagram fica lá. Isto aqui é sobre o peso do
   app, não sobre apagar o que a turma já viu.

## Ao gerar várias semanas de uma vez

Aprendido gerando as semanas 8 a 13 de uma sentada:

1. **Uma por vez, sempre.** Enquanto o Gemini está desenhando, o botão de
   enviar vira botão de **parar**. Mandar o pedido seguinte cedo demais
   cancela o anterior — foi assim que as semanas 9, 10 e 11 sumiram na
   primeira rodada, sem aviso nenhum. Espere a imagem aparecer antes de
   escrever a próxima.
2. **O índice das imagens não é confiável.** A página descarrega as imagens
   que saíram da tela, e a lista muda de ordem entre uma chamada e outra.
   Antes de capturar, confira o **título da faixa de cima** de cada imagem;
   não confie na posição.
3. **Recusa genérica ("não posso te ajudar com isso")** costuma vir de uma
   cena, não do tema. Na semana 9 foi "correntes se partindo, pessoas
   oprimidas"; trocada por "um portão de ferro se abrindo e a luz da manhã
   entrando", passou na hora. Suavize a cena e reenvie — não mude a lição.

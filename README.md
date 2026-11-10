# Comparador de UI — protótipo vs implementação

Revisão visual para quem precisa responder uma pergunta simples: **a tela implementada ficou fiel ao protótipo?**

O arquivo `comparador-ui-review.html` é a ferramenta inteira. Abra no navegador, carregue o print do design e o print da implementação e compare os dois no mesmo lugar.

## A ideia

Design e código se encontram tarde demais. O protótipo sai do Figma, a tela sai do navegador, e a revisão vira uma caça de “será que esse botão era assim?”. Prints de tamanhos diferentes pioram isso: a mesma tela, com outra margem ou outra resolução, parece cheia de erros que não existem.

Este comparador trata a revisão como uma sessão de QA visual.

1. As duas imagens entram lado a lado.
2. A análise alinha o conteúdo. Margem, espaço vazio e deslocamento que só existem porque os arquivos têm tamanhos diferentes não viram achado.
3. O que muda de verdade — uma cor, um texto, um controle — ganha uma marca em cima do elemento, nos dois lados.
4. O revisor confirma, anota, monta o checklist e gera o relatório da tela.

Um botão **Log out** que saiu amarelo na implementação e claro no protótipo é um achado. O vão entre esse botão e o vizinho, quando as capturas não têm o mesmo tamanho, não é.

## Como usar

Abra `comparador-ui-review.html` no navegador. Preencha a tela, a sprint e quem revisa. Arraste o protótipo para o painel da esquerda e a implementação para o da direita.

| Modo | Para que serve |
| --- | --- |
| Lado a Lado | Ver as duas telas juntas |
| Slider | Revelar uma imagem sobre a outra |
| Sobreposição | Fundir as duas com opacidade |
| Onion Skin | Checar encaixe de contorno |
| Análise | Marcar as divergências automaticamente |

Na análise, o modo **Anotado** numera cada achado e mostra o recorte do protótipo e da implementação. Os outros modos (heatmap, destaque, só diferenças, texto/conteúdo) mostram o mesmo resultado de outro ângulo.

Abaixo da imagem ficam o checklist de layout, tipo, cor, componentes, estados e interação, os achados (bug, melhoria, dúvida, conforme) e os questionamentos para design ou desenvolvimento. **Gerar Relatório** monta o resumo da revisão. **Salvar Sessão** guarda o trabalho num JSON para continuar depois.

## O que a análise considera

A comparação é feita no navegador, em cima dos pixels das duas imagens.

- O conteúdo das duas capturas é encaixado num mesmo quadro. Resolução e margem diferentes não deslocam a marca.
- Um elemento que só mudou de lugar por causa do tamanho da imagem é ignorado.
- Uma cor ou um conteúdo que não existe do outro lado permanece. A moldura fica no controle que mudou, não num bloco solto da tela.

A análise aponta. Quem revisa decide o que é bug, o que é intencional e o que precisa de pergunta.

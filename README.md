<p align="center">
  <img src="icon-192.png" width="96" alt="Ícone do Gerador de Quebra-Cabeça">
</p>

<h1 align="center">Gerador de Quebra-Cabeça · Jigsaws Galore</h1>

<p align="center">
  Transforme qualquer imagem em um quebra-cabeça do <b>Jigsaws Galore</b>, em alta resolução, direto no navegador.
  <br><br>
  <a href="https://walisson-olv.github.io/gerador-quebra-cabeca-jigsaws-galore/"><b>▶ Abrir o gerador</b></a>
  &nbsp;·&nbsp;
  <a href="https://github.com/Walisson-olv/gerador-quebra-cabeca-jigsaws-galore/releases/latest"><b>⬇ Baixar para o computador</b></a>
</p>

<p align="center">
  <img src="docs/2-imagem.png" width="720" alt="Gerador com uma imagem escolhida e a grade de peças por cima">
</p>

---

## Para que serve

A versão gratuita do Jigsaws Galore (**Jigsaws Galore Play**) não deixa criar quebra-cabeças com fotos próprias, e as imagens que vêm com o jogo têm resolução baixa (cerca de 735 × 588 pixels).

O **Gerador de Quebra-Cabeça** resolve isso: você escolhe uma imagem, dá um nome e clica em **Importar quebra-cabeça**. A página monta um arquivo `.jsm`, o formato que o jogo usa, com a sua imagem em até **2000 pixels**. Depois é só colocar esse arquivo na pasta do jogo.

- **Alta resolução:** até 2000 px no lado maior, quase 3× a resolução das imagens originais.
- **Privado:** tudo acontece no seu navegador. A imagem não é enviada para nenhum servidor.
- **Sem instalar nada:** funciona no Chrome, Edge, Firefox e Safari, no Windows e no Mac.
- **Funciona offline:** dá para instalar como app ou baixar a versão para computador.
- **Imagens verticais e horizontais**, em JPG, PNG, WEBP, GIF ou BMP.

## Como é

| 1. Escolha a imagem | 2. Dê um nome | 3. Pronto |
|---|---|---|
| <img src="docs/1-inicio.png" alt="Tela inicial do gerador"> | <img src="docs/2-imagem.png" alt="Imagem escolhida com a grade de peças"> | <img src="docs/3-pronto.png" alt="Quebra-cabeça gerado e instruções"> |

<p align="center">
  <img src="docs/4-celular.png" width="260" alt="Gerador no celular, em tema escuro">
  <br><sub>Também funciona no celular e se adapta ao tema escuro.</sub>
</p>

## Como usar

1. Abra o [gerador](https://walisson-olv.github.io/gerador-quebra-cabeca-jigsaws-galore/).
2. Clique na área pontilhada (ou arraste uma imagem para ela).
3. Escreva o nome do quebra-cabeça. Os acentos são removidos, porque o jogo não os mostra.
4. Clique em **Importar quebra-cabeça**. O arquivo `.jsm` é baixado.
5. Coloque o arquivo na pasta **More Jigsaws** do jogo:

   | Sistema | Pasta |
   |---|---|
   | **Windows** | No Explorador de Arquivos, digite `%APPDATA%` na barra de endereço e entre em **Jigsaws Galore → Jigsaws → More Jigsaws** |
   | **Mac** | No Finder, aperte **⇧⌘G** e cole `~/Library/Application Support/Jigsaws Galore Free/Jigsaws/More Jigsaws` |

6. Feche o jogo e abra de novo. O quebra-cabeça aparece em **More Jigsaws**.

> **Dica:** a pasta certa é a que tem outros arquivos `.jsm`, como `Sorrento.jsm`. Se ela não existir, abra o jogo uma vez: ele cria a pasta na primeira vez.

Para tirar um quebra-cabeça, apague o arquivo `.jsm` dele dessa pasta e reabra o jogo.

## Perguntas frequentes

**Funciona com a versão paga do Jigsaws Galore?**
O arquivo usa o mesmo formato (versão 7). A pasta pode ter outro nome, como `Jigsaws Galore` em vez de `Jigsaws Galore Free`.

**Posso escolher a quantidade de peças?**
Sim, no próprio jogo: no painel verde antes do **Play**, ou em **Tools → Piece Size...**

**A imagem ficou borrada.**
Use uma imagem com pelo menos 1500 pixels de largura. O gerador avisa quando a imagem é pequena.

**Já testado no Windows?**
O formato foi validado no Jigsaws Galore Play para Mac. O Windows deve aceitar o mesmo arquivo, mas ainda não foi testado. Se der problema, abra uma *issue*.

## Como funciona

O arquivo `.jsm` do Jigsaws Galore tem três partes: um cabeçalho, uma miniatura em BMP e a imagem em JPEG. O gerador:

1. redimensiona a imagem para até 2000 px e gera o JPEG;
2. gera a miniatura de 240 px em BMP de 24 bits;
3. monta o cabeçalho a partir de um modelo, sem textos do jogo original, com o nome, o tamanho da imagem e a posição de cada parte.

Tudo está em um único arquivo, [`index.html`](index.html), sem bibliotecas externas.

---

## ⬇ Baixar e usar no seu computador

Você pode deixar o gerador instalado na sua máquina e usar sem internet. Escolha uma das opções:

### Opção 1: instalar como aplicativo (Chrome ou Edge)

1. Abra o [gerador](https://walisson-olv.github.io/gerador-quebra-cabeca-jigsaws-galore/).
2. Clique em **Instalar no computador** no fim da página, ou no ícone de instalar na barra de endereço.
3. Ele vira um app com ícone próprio no menu Iniciar (Windows) ou no Launchpad (Mac) e funciona offline.

### Opção 2: baixar o arquivo

1. Vá em [**Releases**](https://github.com/Walisson-olv/gerador-quebra-cabeca-jigsaws-galore/releases/latest) e baixe `Gerador-de-Quebra-Cabeca.zip`.
2. Extraia o zip em qualquer pasta (por exemplo, Documentos).
3. Dê dois cliques em **Gerador de Quebra-Cabeca.html**. Ele abre no navegador e funciona sem internet.

<sub>Projeto independente, sem ligação com a Gray Design Associates, criadora do Jigsaws Galore. Use apenas imagens que você tem direito de usar.</sub>

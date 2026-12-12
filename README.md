# Kart Totem Race

Jogo de corrida de kart para totens touch em eventos de live marketing. Feito em HTML, CSS e JavaScript puros, num único arquivo, sem dependências e sem build.

**Jogue agora:** https://joelsonsam.github.io/kart-totem-race/

> **EN:** A zero-dependency, single-file HTML5 kart racing game built for touchscreen kiosks at live-marketing events. Designed for vertical 9:16 screens, it works offline and can be packaged as an Android APK.

## Como funciona

- O piloto digita o nome e começa a corrida.
- A pista tem 3 faixas. Para trocar de faixa, deslize o dedo para os lados (ou use as setas do teclado).
- Desvie dos obstáculos, pegue as moedas e colete os jacarés do **Prêmio CAIO**.
- A dificuldade cresce ao longo do percurso: a velocidade aumenta e os obstáculos aparecem com mais frequência. Nada é aleatório na progressão, então todo mundo enfrenta a mesma curva.
- Quem chega mais longe sobe no pódio: bronze, prata e ouro.
- Um ranking local guarda as melhores pontuações do evento.

## Feito para totem

- Palco vertical 9:16, pensado para totens e tablets em pé.
- Controle só por toque, sem acelerador nem freio: qualquer pessoa entende em segundos.
- Funciona offline depois de carregado, sem servidor e sem banco de dados.
- O ranking fica salvo no próprio aparelho (`localStorage`).
- Pode ser adicionado à tela inicial do iPhone e empacotado como APK Android (Cordova).

## Rodando localmente

Não precisa instalar nada. Baixe o repositório e abra o `index.html` no navegador.

```bash
git clone https://github.com/Joelsonsam/kart-totem-race.git
cd kart-totem-race
open index.html
```

## Personalizando para outra marca

Todas as regras do jogo ficam no objeto `GAME`, dentro do `index.html`: número de faixas, velocidade, ritmo dos obstáculos, chance de moedas e pontuação de cada troféu. Cores, logo e textos podem ser trocados para adaptar o jogo a outros clientes e eventos.

## Estrutura

```
index.html            jogo completo (HTML, CSS e JS)
apple-touch-icon.png  ícone para tela inicial e favicon
```

## Créditos

Criado por [Joelson Sampaio](https://github.com/Joelsonsam), designer na Mude! Agência de Live Marketing, Fortaleza - CE.

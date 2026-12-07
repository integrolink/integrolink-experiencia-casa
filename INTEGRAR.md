# Demonstração IntegroLink Casa

A aplicação e a maquete formam um projeto estático. Todos os comandos, leituras e avisos são simulados no navegador. O projeto não pede conta e não liga a uma instalação Home Assistant.

## Partilhar o link

https://integrolink-casa-demo.bracedtitan.chatgpt.site/

## Incorporar no site IntegroLink

Num editor que permita adicionar HTML, coloca este bloco na página de demonstração. Mantém uma ligação para abrir a experiência separadamente, especialmente útil em ecrãs táteis.

```html
<iframe
  src="https://integrolink-casa-demo.bracedtitan.chatgpt.site/"
  title="Demonstração interativa IntegroLink Casa"
  style="display:block;width:100%;height: min(900px, calc(100dvh - 80px));min-height:540px;border:0;border-radius:24px"
  allow="fullscreen"
  allowfullscreen
  loading="lazy"
></iframe>
```

Se preferires alojar a demo no mesmo domínio do teu site, publica esta pasta inteira, incluindo `vendor`, numa rota como `/experimentar/`. O ponto de entrada é `index.html`. Os ficheiros JavaScript e as imagens usam caminhos relativos. O servidor deve servir `.js` como JavaScript e `.svg` como SVG.

## Rever e editar no PC

Abre esta pasta no VS Code. `app.js` contém as divisões, os equipamentos, os cenários e a energia simulada. `house.js` contém a moradia 3D, a iluminação de dia e de noite e as animações. `styles.css` define a apresentação nos diferentes ecrãs. A pasta `vendor` contém o Three.js e a respetiva licença.

Com Python instalado, abre um terminal nesta pasta e corre:

```powershell
py -m http.server 8080 --bind 127.0.0.1
```

Depois abre http://127.0.0.1:8080/. Em iPad e ecrãs táteis, usa o link direto para dar mais espaço à demo.

## Utilizar numa feira

1. Abre a demo e toca em **Começar a explorar**.
2. Num iPad ou computador, vê a app e a maquete lado a lado. Em telemóveis, a casa fica por cima dos controlos e a app desliza abaixo.
3. Usa **Exterior**, **Rés-do-chão** e **1.º andar** para mostrar cada piso. Toca no relógio para passar a noite: os estores fecham e o jardim acende.
4. Experimenta os cenários **Festa na piscina** e **Cinema**. Em **Segurança**, toca à campainha e abre o portão ao estafeta, ou simula fumo e uma fuga de água.
5. Para um aviso de intrusão, escolhe **Ausente** e liga uma luz diretamente na maquete.
6. Usa **Repor demonstração** entre visitantes. O botão de ecrã inteiro aparece quando o navegador disponibiliza essa função.

## O que a demo representa

- Moradia de dois pisos com 11 zonas: sala, cozinha, escritório, entrada, garagem, lavandaria e técnica, suite, quarto, casa de banho, jardim e piscina.
- Iluminação, fita LED com cor, estores, cortinas, pérgula bioclimática, portões, fechadura, climatização por divisão, piso radiante, toalheiro, televisão e áudio multi-room.
- Piscina com cobertura motorizada, filtração, aquecimento e iluminação com cor. Rega do relvado e rega gota a gota dos canteiros.
- Alarme com três modos, videoporteiro, três câmaras, detetor de fumo, sensor de inundação com válvula de corte e sirene.
- Energia: painéis solares, bateria doméstica, carregador do carro com excedente solar e tarifa bi-horária. Os valores são fictícios.
- As imagens das câmaras são geradas a partir da maquete. Os sensores são acionados pelo visitante.
- Os avisos aparecem dentro da app simulada. Numa instalação real, as notificações dependem do dispositivo, da integração e da automatização configurada.

Documentação de referência:

- https://www.home-assistant.io/docs/configuration/entities_domains/
- https://www.home-assistant.io/integrations/rainbird/
- https://www.home-assistant.io/docs/energy/solar-panels/


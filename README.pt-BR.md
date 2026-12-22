# Caio Silva

[English](README.md) · [Español](README.es.md) · **Português (Brasil)**

<p align="center"><img src="assets/banner.svg" alt="Uma placa de circuito com um chip que leva o nome Caio F A Silva, conectado a uma cadeia de App, API, Edge e PLC" width="100%"></p>

Desenvolvedor full-stack que também desce até o hardware: do app que as pessoas usam, passando pela API e pelo dispositivo edge, até o relé do PLC que liga uma máquina de verdade. Brasileiro, moro na Espanha.

Pego processos antigos e modernizo de verdade. Quando o problema não está no código, está na placa, e eu desço até lá.

## SinSin

*Fundador · Em produção*

Um SaaS multi-tenant com edge IoT para lava-jatos self-service. Fundei e construí a SinSin, e ela está em produção em vários lava-jatos na Espanha. O código é privado, então explico aqui como ela funciona.

### Como funciona

```text
app + painel web ↔ API ↔ MQTT
  ↔ Edge ↔ Modbus ↔ PLC
```

- **Box**: uma placa própria em cada box, com o moedeiro, os botões, os relés e um LCD. Eu escrevo o firmware dela. Ela conversa com o edge via MQTT na rede local.
- **Edge**: um mini PC dentro do lava-jato, com Python 3.12. É o cérebro: guarda localmente o saldo, os tempos e os programas de lavagem, e controla um PLC com 30 relés via Modbus TCP.
- **Nuvem**: uma VPS que hospeda um broker MQTT Mosquitto com controle de acesso por perfil, uma API em Laravel 11, uma PWA em React + Vite (painel do dono, app do cliente, quiosque) e Postgres com Supabase Auth. Registra o faturamento, envia comandos (créditos pelo app, atualizações) e disponibiliza o painel multiempresa.

### Regras de projeto

- Se a internet cair, o lava-jato continua funcionando. Os tickets esperam em uma fila offline no edge e são reenviados quando a conexão volta.
- Cada mudança passa por uma branch e pelos testes antes de chegar à main. O servidor pega a main com um merge somente fast-forward. Nada é editado em produção.
- Os edges são atualizados remotamente. O próprio edge recusa a atualização enquanto houver alguma máquina em uso.
- Não há segredos no repositório. Cada edge se autentica com o próprio token.

### O que faz

**Para o cliente**

- Pagar no box com moedas, fichas, cartão ou pelo app.
- Recarregar o app com cartão, Google Pay, Apple Pay ou Bizum, e ganhar crédito extra a cada recarga.
- Escolher um programa de lavagem e deixar que o sistema defina o tempo de cada etapa.

**Para o dono**

- Acompanhar o faturamento em um único painel multiempresa.
- Colocar qualquer máquina em funcionamento e, se uma falhar, trocar o cliente de máquina.

## UT61 Viewer

*Código aberto · macOS*

[UT61 Viewer](https://github.com/MayDayCaio/ut61-viewer) é um app nativo para macOS (Swift, SwiftUI) que mostra ao vivo as leituras dos multímetros UNI-T UT61B+/D+/E+ via USB. O software oficial só roda no Windows, então criei um para Mac: gráfico ao vivo, estatísticas, modo hold e relativo, alarmes, leitura na barra de menus, minijanela e exportação em CSV. Disponível em inglês, espanhol e português do Brasil.

## Orla

*Grátis · macOS · Código privado*

[Orla](https://orla.dustdevs.es/en/) é um app nativo de barra de menus que transforma as bordas do trackpad do Mac em controles: volume à direita, brilho à esquerda, luz do teclado em cima e música embaixo. Com um toque duplo em um canto, você abre o Claude ou o app que escolher, silencia o som ou o microfone, ou bloqueia a tela. Com dois dedos sobre a parte de cima de uma janela, você a posiciona. O ponteiro não se move durante o gesto e o trackpad vibra a cada passo. Escrito do zero em Rust, com AppKit por meio do objc2, e com 663 testes automatizados. Não se conecta à internet: sem contas, estatísticas nem atualizador. Disponível em inglês e espanhol, para notebooks Mac com Apple silicon.

## caiosilva.me

[caiosilva.me](https://caiosilva.me) é o meu site, em inglês, espanhol e português do Brasil. Ele segue o caminho do sinal da SinSin, da moeda à nuvem, com uma sessão de lavagem simulada em que você pode cortar a internet.

## Stack

Firmware de microcontrolador para as minhas próprias placas · Python 3.12 · Modbus TCP · MQTT (Mosquitto) · Laravel 11 · React + Vite · Postgres · Supabase Auth · Swift · SwiftUI · Rust · AppKit

## Contato

Tem um processo que ainda depende de moedas, papel ou achismo? Vamos conversar.

- Site: [caiosilva.me](https://caiosilva.me)
- Instagram: [@mayday_caio](https://instagram.com/mayday_caio)
- E-mail: [caiofabriciodearaujosilva@gmail.com](mailto:caiofabriciodearaujosilva@gmail.com)

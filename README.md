<p align="center">
  <img src="img/banner.jpg" alt="Case Fabiano Barbearia: app de agendamento para barbearia" width="100%">
</p>

<p align="center">
  <a href="https://fabiano.dnsites123.com"><img src="https://img.shields.io/badge/Testar_a_demonstra%C3%A7%C3%A3o-C8FF1F?style=for-the-badge&logoColor=030a26" alt="Testar a demonstração"></a>
  <a href="https://www.instagram.com/__techsolution__"><img src="https://img.shields.io/badge/Siga_no_Instagram-E4405F?style=for-the-badge&logo=instagram&logoColor=white" alt="Siga no Instagram"></a>
  <a href="https://wa.me/5514991556986"><img src="https://img.shields.io/badge/Fale_no_WhatsApp-25D366?style=for-the-badge&logo=whatsapp&logoColor=white" alt="WhatsApp"></a>
</p>

> **Sobre este case:** a **Fabiano Barbearia** é um cliente real de Promissão/SP, e este case foi publicado **com a autorização do dono**. O **código é privado**. Aqui você vê as telas, as regras de negócio e as decisões do projeto. Os nomes de clientes e os valores que aparecem no painel são **dados de exemplo**.

---

## O problema

Uma barbearia de bairro, com um barbeiro só, organizava a agenda **pelo WhatsApp e de cabeça**:

- O barbeiro parava o corte para responder mensagem e combinar horário.
- Cliente que **marcava e faltava** ocupava a vaga de quem viria de verdade.
- Não havia controle de **quanto entrou no dia** nem de quem era cliente fiel.
- Os sistemas prontos do mercado eram **caros e complicados** para quem só usa o celular.

## A solução

Um **aplicativo de agendamento sob medida (PWA)**: o cliente abre pelo link da bio do Instagram, marca em **3 toques e sem senha**, e pode instalar o app na tela do celular. O barbeiro controla tudo pelo **painel no celular dele**: agenda, faltas, cartão fidelidade e caixa.

<p align="center">
  <img src="img/demo.gif" alt="Demonstração das telas do app" width="320">
</p>

---

## As telas, uma por uma

### 1. Tela inicial e cartão fidelidade
<img src="img/01-inicio.jpg" alt="Tela inicial e cartão fidelidade" width="100%">

- A **foto da fachada** em destaque e um selo dizendo se a barbearia está **aberta agora**.
- O **cartão fidelidade** fica bem visível: a cada 10 atendimentos, o cliente ganha um brinde. Pedido do próprio dono, para o cliente "se sentir privilegiado".
- Visual tirado da identidade da barbearia: o grafite da placa e o **vermelho e branco** das listras.

### 2. Marcar o horário
<img src="img/02-marcar.jpg" alt="Escolher serviço, dia e horário" width="100%">

- Os **preços da tabela da parede**, com o tempo de cada serviço.
- Só aparecem horários em que o serviço **cabe inteiro**, já com **10 minutos de intervalo** entre um cliente e outro.
- Cada etapa tem uma **foto da barbearia de fundo**.

### 3. Confirmação
<img src="img/03-confirmar.jpg" alt="Dados e horário marcado" width="100%">

- Só **nome e WhatsApp**, uma única vez. Sem senha.
- Depois de marcar, o cliente avisa o barbeiro no WhatsApp com 1 toque e salva o horário na agenda do celular.

### 4. Meu horário, instalar e vir sem marcar
<img src="img/04-meu-horario.jpg" alt="Meu horário e convite para instalar" width="100%">

- O próprio cliente **troca ou cancela** até 2 horas antes, sem precisar mandar mensagem.
- Botão **"Instalar"**: no Android abre a instalação do próprio celular; no iPhone mostra os 3 toques com desenho.
- Para quem não gosta de app: algumas faixas de horário ficam **fora do app**, para quem prefere chegar e ser atendido por ordem de chegada.

### 5. O painel do barbeiro
<img src="img/05-painel.jpg" alt="Painel do dia" width="100%">

- Clientes do dia, vagas livres e **quanto entrou no caixa**.
- Avisos: quem **completou o cartão fidelidade** e quem está **faltando muito**.
- A agenda do dia numa lista só: horários marcados, faixas por ordem de chegada (listradas) e horários livres que dá para **bloquear**.

### 6. Atendido, Faltou e Chegou sem marcar
<img src="img/06-atendimento.jpg" alt="Registrar atendimento e cliente sem horário" width="100%">

- **Atendido:** escolhe Pix, dinheiro ou cartão. O valor vai para o caixa e o cliente ganha o selo.
- **Faltou:** soma uma falta no histórico do cliente.
- **Chegou sem marcar:** lança o cliente em 2 toques, para o caixa e a fidelidade continuarem certos.

### 7. Cliente que falta muito
<img src="img/07-faltosos.jpg" alt="Ficha do cliente e o que o bloqueado vê" width="100%">

- A ficha mostra **faltas, desmarcações em cima da hora e selos**.
- Com um toque, o barbeiro **bloqueia o agendamento pelo app**. Para esse cliente, a agenda aparece sempre como **"cheia nesta semana"**, com um botão para falar no WhatsApp. Sem confronto, como o dono pediu.

### 8. Caixa e ajustes
<img src="img/08-caixa-ajustes.jpg" alt="Caixa e ajustes" width="100%">

- Quanto entrou **hoje, na semana e no mês**, separado por forma de pagamento.
- O próprio barbeiro ajusta **preços, tempos, intervalo, horários, o brinde** e pausa a agenda nas férias.

---

## Destaques do projeto

| | |
|---|---|
| **Feito para o celular** | O barbeiro não tem computador: tudo funciona no celular dele. Botões grandes, letra grande e poucas opções por tela. |
| **Sem senha para o cliente** | Só nome e WhatsApp. Quanto menos atrito, mais gente marca. |
| **Regras de quem vive a rotina** | Intervalo entre clientes, horários para quem chega sem marcar, bloqueio de faltosos e fidelidade vieram de **áudios do próprio dono**. |
| **Horário nunca duplica** | O servidor confere cada marcação; se duas pessoas tentam o mesmo horário no mesmo segundo, só uma consegue. |
| **Custo baixo** | Roda na hospedagem que já existia, sem mensalidade de plataforma. |

## Tecnologias

<p>
  <img src="https://img.shields.io/badge/PWA-5A0FC8?style=flat-square&logo=pwa&logoColor=white" alt="PWA">
  <img src="https://img.shields.io/badge/JavaScript-F7DF1E?style=flat-square&logo=javascript&logoColor=000" alt="JavaScript">
  <img src="https://img.shields.io/badge/Node.js-339933?style=flat-square&logo=nodedotjs&logoColor=white" alt="Node.js">
  <img src="https://img.shields.io/badge/Express-000000?style=flat-square&logo=express&logoColor=white" alt="Express">
  <img src="https://img.shields.io/badge/MySQL-4479A1?style=flat-square&logo=mysql&logoColor=white" alt="MySQL">
  <img src="https://img.shields.io/badge/Hostinger-673DE6?style=flat-square&logo=hostinger&logoColor=white" alt="Hostinger">
</p>

## O que é público e o que é sigiloso

| Público neste repositório | Fica privado |
|---|---|
| Telas, textos, regras de negócio e a **demonstração com dados de exemplo** | Código-fonte, banco de dados, dados dos clientes da barbearia e configurações do servidor |

## Situação

**Em desenvolvimento.** A demonstração é a maquete aprovada pelo dono (os dados ficam só no seu navegador). O sistema completo, com banco de dados e avisos no celular do barbeiro, entra em uso em **janeiro de 2027**.

---

<p align="center">
  <b>Precisa de um app assim para o seu negócio?</b><br>
  Eu sou o Danilo, da <b>TechSolution</b>. Crio sites, sistemas e aplicativos sob medida.<br><br>
  <a href="https://www.instagram.com/__techsolution__"><b>Siga @__techsolution__ no Instagram</b></a> para ver mais projetos e bastidores ·
  <a href="https://wa.me/5514991556986">WhatsApp</a> ·
  <a href="https://techsolution-links.vercel.app">Site</a>
</p>

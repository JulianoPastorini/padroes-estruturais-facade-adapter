<div align="center">

# ☕ A Padaria & Cafeteria da Clara
### Engenharia de Software II — Padrões de Projeto (GoF)

<br/>

[![Google Slides](https://img.shields.io/badge/VER_APRESENTAÇÃO-GOOGLE_SLIDES-F4B400?style=for-the-badge&logo=googleslides&logoColor=1E1E1E)](https://docs.google.com/presentation/d/1_ygAz0JdjaL8FSPTYJkfDB02jVpy38eZ_SnkPRB6DYo/edit?usp=sharing)
[![Slides PDF](https://img.shields.io/badge/BAIXAR_SLIDES-PDF-D93025?style=for-the-badge&logo=adobeacrobatreader&logoColor=white)](./apresentacao-facade-adapter.pdf)

[![Categoria](https://img.shields.io/badge/CATEGORIA-PADRÕES_ESTRUTURAIS_(GoF)-E65100?style=for-the-badge&logo=diagramsdotnet&logoColor=white)](#5--a-revelação--ligação-com-os-padrões)
[![Facade](https://img.shields.io/badge/PADRÃO_1-FACADE-0288D1?style=for-the-badge&logo=buffer&logoColor=white)](#-mapeamento--padrão-facade)
[![Adapter](https://img.shields.io/badge/PADRÃO_2-ADAPTER-2E7D32?style=for-the-badge&logo=plug&logoColor=white)](#-mapeamento--padrão-adapter)
[![UniSenac](https://img.shields.io/badge/UNISENAC_RS-ENGENHARIA_DE_SOFTWARE_II-1A237E?style=for-the-badge&logo=academia&logoColor=white)](#-integrantes)

</div>

---

## 🎯 Sobre o Projeto

Este repositório reúne o material escrito e os slides do trabalho de **Storytelling sobre Padrões de Projeto (GoF)** da disciplina de **Engenharia de Software II (UniSenac Pelotas)**.

Em vez de apenas recitar definições técnicas, utilizamos uma única narrativa do cotidiano — **A Padaria & Cafeteria da Clara** — para demonstrar na prática qual problema cada padrão estrutural resolve, como a operação funciona *sem* e *com* os padrões e quais são seus limites em software real.

- **Apresentação Online (Google Slides):** [Acessar slides da apresentação](https://docs.google.com/presentation/d/1_ygAz0JdjaL8FSPTYJkfDB02jVpy38eZ_SnkPRB6DYo/edit?usp=sharing)
- **Versão para Entrega (PDF):** [`apresentacao-facade-adapter.pdf`](./apresentacao-facade-adapter.pdf)

---

## 📖 A História: A Padaria & Cafeteria da Clara

### 1. 🥐 Personagem e Cenário
**Clara** administra uma padaria e cafeteria artesanal de bairro que começou pequena, mas ganhou fama rapidamente por um diferencial: servir **cafés da manhã completos**, frescos e montados na hora.

### 2. 🔥 O Problema (Duplo)
Com o crescimento expressivo do movimento, a operação começou a travar em duas frentes distintas:

> [!WARNING]
> **Problema A — Complexidade Interna (Produção e Entrega no Salão)**  
> Para montar uma única bandeja de café completo, a equipe precisa acionar e sincronizar vários setores independentes ao mesmo tempo: **forno de pães**, **máquina de café expresso**, **chapa de frios** e **corte de frutas**. Cada setor possui seu próprio ritmo, tempo de preparo e fila.

> [!WARNING]
> **Problema B — Incompatibilidade Externa (Pedidos, Entrega e Pós-Venda)**  
> Uma rede de hotéis vizinha fechou parceria para encomendar cafés da manhã diários para seus hóspedes. Porém, o hotel envia os pedidos no formato da sua ficha interna de reservas (apenas por código de quarto e nome de pacote — ex.: *"Quarto 302 — Pacote Executivo"*). Esse formato chega incompatível com a comanda da padaria e sem as orientações e dados necessários para produção, entrega e pós-venda — por exemplo, se a padaria precisasse emitir uma nota fiscal individual ou identificar a entrega por hóspede, não conseguiria por não possuir o nome nem os dados individuais das pessoas.

### 3. 💥 A Tentativa Ingênua (Sem os Padrões)
- **No salão *(sem Facade)*:** Cada garçom ou cliente ia pessoalmente de balcão em balcão pedir cada item separado (um no forno, outro na chapa, outro na máquina de café). Com o salão cheio, isso gerava filas internas, itens esquecidos, pão esfriando enquanto o café atrasava e entregas chegando incompletas na mesa.
- **Com a rede de hotéis *(sem Adapter)*:** Clara tentou traduzir manualmente cada ficha do hotel para o caderno da cozinha e pediu que o hotel alterasse o próprio sistema de reservas para enviar os dados no padrão da padaria. O hotel recusou mudar seu sistema por causa de um fornecedor, e a transcrição manual provocou erros de quantidade, entregas trocadas e retrabalho no fechamento financeiro.

### 4. 💡 A Virada (Com os Padrões)
- **Solução interna *(Facade)*:** Clara criou um ponto de entrada único chamado **Balcão de Combos Matinais**. Agora o garçom faz apenas um pedido simples (*"Combo Manhã"*), sem precisar conhecer a rotina de cada setor. Um coordenador nos bastidores recebe esse pedido, aciona forno, chapa, máquina de café e frutas na ordem correta e devolve a bandeja pronta e quentinha.
- **Solução externa *(Adapter)*:** Para atender os hotéis, Clara colocou um **Atendente de Parcerias** na recepção atuando como ponte tradutora. Ele recebe a ficha do hotel, converte códigos de quarto e pacotes para o formato exato esperado pelo Balcão de Combos — já estruturando as orientações de produção, entrega e faturamento — e devolve a confirmação no modelo que o hotel exige. **Nem a cozinha da padaria nem o sistema do hotel precisaram ser alterados.**

---

## 🧩 5. A Revelação — Ligação com os Padrões

Abaixo, a arquitetura unificada que mostra como os dois padrões trabalham juntos na operação da padaria:

```mermaid
flowchart LR
    H["🏨 Rede de Hotéis<br/>(Adaptee)"] -->|Ficha: Quarto + Pacote| AD["🔌 Atendente de Parcerias<br/>(Adapter)"]
    G["🧑‍🍳 Garçom / Salão<br/>(Client)"] -->|Pedido: Combo Manhã| FA
    AD -->|Pedido Padrão / Target| FA["🚪 Balcão de Combos<br/>(Facade)"]

    subgraph Subsistema ["⚙️ Cozinha / Subsistema Complexo"]
        S1["🥖 Forno de Pães"]
        S2["☕ Máquina de Expresso"]
        S3["🧀 Chapa de Frios"]
        S4["🍓 Corte de Frutas"]
    end

    FA --> S1
    FA --> S2
    FA --> S3
    FA --> S4

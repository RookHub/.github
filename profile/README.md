<div align="center">

<img src="assets/rookhub_logo.jpg" alt="RookHub" width="220" />

# RookHub

**Visão computacional para o xadrez físico.**

*Transformando tabuleiros comuns em tabuleiros inteligentes sem sensores eletrônicos por meio de um ecossistema modular.*

<p>
  <img src="https://img.shields.io/badge/Vis%C3%A3o_Computacional-Xadrez_F%C3%ADsico-167943?style=for-the-badge&labelColor=181B20" alt="Visão Computacional" />
  <img src="https://img.shields.io/badge/Mobile-Android-F5CE3E?style=for-the-badge&labelColor=181B20" alt="Android" />
  <img src="https://img.shields.io/badge/Hardware-RookHand-167943?style=for-the-badge&labelColor=181B20" alt="RookHand" />
  <img src="https://img.shields.io/badge/Open_Source-RookRules_(MIT)-F5CE3E?style=for-the-badge&labelColor=181B20" alt="RookRules MIT" />
</p>

</div>

---

## Sobre a RookHub

A **RookHub** é uma organização de tecnologia focada em visão computacional aplicada ao xadrez físico. Nosso objetivo é levar registro automático em PGN, análise local e partidas online para qualquer tabuleiro físico de torneio — usando apenas a câmera de um celular, software modular e hardware dedicado.

---

## Ecossistema RookHub

| Módulo | Descrição |
| --- | --- |
| **RookSync** | Aplicativo e pipeline de visão computacional que acompanham partidas em tabuleiros físicos direto no celular: calibração automática, detecção de lances, exportação em PGN, revisão com motor local, sincronização com relógio e partidas online no Lichess jogadas no tabuleiro real. |
| **RookHand** | Suporte/braço articulado modular em "L" (Top-Down 90°) projetado para posicionar a câmera do celular com enquadramento estável sobre tabuleiros oficiais (50 × 50 cm). |

---

## Open Source

| Projeto | Descrição | Licença |
| --- | --- | --- |
| **[RookRules](https://github.com/hanrri/RookRules)** | Motor leve de regras de xadrez em Python puro (zero dependências de runtime) utilizado no ecossistema RookHub. Implementa `Board`, FEN/EPD, geração exata de lances validada com Perft, conversão `UCI ↔ SAN` e leitura/escrita de PGN. | MIT |

---

## Como tudo se conecta

```text
  [ Tabuleiro Físico ]
           │
           ▼  (câmera top-down 90° posicionada com o RookHand)
     [ RookSync ]  ──►  Visão computacional + inferência (RookRules)
           │
           ├──►  Exportação PGN & revisão/análise local
           ├──►  Sincronização com relógio (segundo celular via BLE / rede local)
           └──►  Partidas online no Lichess jogadas no tabuleiro físico
```

---

<div align="center">
  <sub>© 2026 <strong>RookHub</strong> · Visão computacional para o xadrez físico.</sub>
</div>

<div align="center">

<img src="assets/rookhub_logo.jpg" alt="RookHub" width="220" />

# RookHub

**Visão computacional para o xadrez físico.**

*Transformando tabuleiros comuns em tabuleiros inteligentes sem sensores eletrônicos por meio de um ecossistema modular.*

<p>
  <img src="https://img.shields.io/badge/Vis%C3%A3o_Computacional-OpenCV-167943?style=for-the-badge&labelColor=181B20" alt="Visão Computacional" />
  <img src="https://img.shields.io/badge/Mobile-Android_%2F_Kotlin-F5CE3E?style=for-the-badge&labelColor=181B20&logoColor=181B20" alt="Android / Kotlin" />
  <img src="https://img.shields.io/badge/Core-Python-167943?style=for-the-badge&labelColor=181B20" alt="Python" />
  <img src="https://img.shields.io/badge/Hardware-CAD_%2F_3D_Print-F5CE3E?style=for-the-badge&labelColor=181B20" alt="Hardware 3D" />
</p>

</div>

---

## Sobre a RookHub

A **RookHub** é uma organização de tecnologia focada em visão computacional aplicada ao xadrez físico. Nosso objetivo é levar registro automático em PGN, análise local e partidas online para qualquer tabuleiro físico de torneio — usando apenas a câmera de um celular, software modular e hardware acessível.

---

## Repositórios do Ecossistema

| Projeto | Descrição | Stack / Formato |
| --- | --- | --- |
| **[RookSyncApp](https://github.com/RookHub/RookSyncApp)** | Aplicativo Android que executa a pipeline de visão computacional direto no celular. Inclui modo câmera, modo relógio com sincronização BLE, partidas offline contra motor local, integração com o Lichess (inclusive no tabuleiro físico) e revisão de partidas. | Kotlin, Android, Python, OpenCV |
| **[RookSync](https://github.com/RookHub/RookSync)** | Núcleo e pipeline de visão computacional para rastreamento de partidas em tabuleiro físico: calibração automática, retificação de perspectiva, detecção de mudanças entre lances, inferência e exportação em PGN. | Python, OpenCV, NumPy |
| **[RookHand](https://github.com/RookHub/RookHand)** | Braço articulado modular em "L" (Top-Down 90°) combinando peças impressas em 3D (PETG) e tubos de alumínio Ø 16 mm para enquadrar tabuleiros oficiais (50 × 50 cm). Inclui CAD paramétrico, STLs prontos e guia de montagem. | Build123d (Python), STEP, STL |
| **[RookRules](https://github.com/hanrri/RookRules)** | Motor próprio de regras de xadrez em Python puro sob licença **MIT** (zero dependências de runtime). Implementa `Board`, FEN/EPD, geração de lances validada com Perft, conversão `UCI ↔ SAN` e leitura/escrita de PGN. | Python (MIT) |

---

## Como tudo se conecta

```text
  [ Tabuleiro Físico ]
           │
           ▼  (câmera top-down 90° posicionada com o RookHand)
  [ RookSync / RookSyncApp ]  ──►  Visão computacional + inferência (RookRules)
           │
           ├──►  Exportação PGN & revisão/análise local
           ├──►  Sincronização com relógio (segundo celular via BLE / rede local)
           └──►  Partidas online no Lichess jogadas no tabuleiro físico
```

---

<div align="center">
  <sub><strong>RookHub</strong> · Visão computacional para o xadrez físico.</sub>
</div>
